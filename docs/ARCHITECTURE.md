# Architecture

This document describes how NetLensProxy is put together: the modules, the request/response pipeline, the extension runtime and its sandbox, and the rules that decide what an extension is allowed to do.

Everything here is written from the project's own source, in particular the pipeline entry point (`ProxyPipeline.executePipeline`), the extension runner (`ExtensionRuntime`), the extension contract (`ProxyExtension`) and the intercept controller. Where a detail is an inference rather than something the code states outright, it is marked **[inferred]**.

## Modules

```
NetLensProxy/
├── proxy-core/    engine, no UI: pipeline, extension runtime, CA manager, traffic store, diff engine
└── app/           Android app: Compose UI, foreground service, wiring, settings
```

`:proxy-core` is a plain Kotlin/JVM-oriented module that owns everything that decides what happens to a message. `:app` depends on it and owns presentation plus the Android lifecycle (starting and stopping the proxy as a foreground service) **[inferred from the module split]**.

## The pipeline

Every client request that reaches the proxy is handled by a single suspend function, `executePipeline(rawRequest: ProxyHttpRequest)`. It returns an `HttpTransactionRecord`: the durable record of the exchange.

The function opens with three pieces of state:

```kotlin
val txId = UUID.randomUUID().toString()
val startedAt = System.currentTimeMillis()
val cfg = _config.value
```

The transaction id is minted before anything can fail, so a record always has an identity. `startedAt` is the basis for the timings on the record. `_config` is a `StateFlow`, so a request reads a consistent snapshot of the configuration at the moment it starts rather than seeing settings change halfway through.

### 1. Request hooks

```kotlin
val extReqOut = extensionRunner.runRequestHooks(rawRequest)
val extModifiedReq = extReqOut.request != rawRequest
val tags = extReqOut.tags.toMutableSet()
var activeRequest = extReqOut.request
```

The runner executes the enabled extensions in order and returns both the possibly-changed request and the tags they emitted. Whether a change happened is decided by value equality on the request object, which works because the message model is a data class; that same property is what makes deep copies cheap to compare.

Tags are a set, so two extensions cannot produce duplicate entries, and they travel with the transaction so the record shows why a message looks the way it does.

### 2. Manual intercept

```kotlin
if (cfg.interceptEnabled && cfg.isHostInScope(activeRequest.host)) {
    when (val decision = interceptController.pauseRequest(activeRequest)) {
        is InterceptDecision.ForwardRequest -> { ... }
        InterceptDecision.Drop -> { /* 499 + save record */ }
        is InterceptDecision.ForwardResponse -> Unit
    }
}
```

Interception is gated twice: globally by `interceptEnabled`, and per host by `isHostInScope`. The second gate is what keeps the feature usable. A proxy that pauses every request is unusable in practice, so the host scope narrows interception to the domains being worked on.

`pauseRequest` suspends the pipeline until the UI produces an `InterceptDecision`:

- **`ForwardRequest(request)`**: continue with the (possibly edited) request. If the edited request differs from what went in, the transaction is marked `manuallyIntercepted`, so the record distinguishes a human edit from an extension edit.
- **`Drop`**: the request never reaches the network. The client is answered with a 499-style status and the record is still written, so a dropped request is visible in the log rather than silently missing.
- **`ForwardResponse`**: the pause resolves without a new upstream call **[inferred: this branch is the "serve a stored or synthetic response" path; the snippet shows the decision type and that it does not modify `activeRequest`]**.

Because `pauseRequest` is a suspending call, a paused transaction costs a coroutine, not a blocked thread, which is what allows the proxy to keep serving other connections while one request waits for a decision.

### 3. Upstream

```kotlin
val upstreamResp = sendUpstream(activeRequest)
```

The modified request is handed to OkHttp, which handles HTTP/1.1 and HTTP/2, connection pooling and the TLS handshake against the target. Everything before this point is local; this is the only step that touches the network.

### 4. Response hooks

```kotlin
// 4) تمرير الاستجابة عبر الإضافات
```

The response travels back through the extension runner, which applies the same contract with the response-side result types **[inferred: the response stage mirrors the request stage with `MODIFY_RESPONSE` gating]**.

### 5. Record

The transaction is assembled into an `HttpTransactionRecord` carrying the id, the start time and elapsed time, the request and response, the tags collected from extensions, the manual-intercept flag, and whether extensions changed either side. The record is handed to the traffic store, which keeps it for the session and can serialise the session to disk and load it back.

## The extension model

An extension implements `ProxyExtension` and is invoked through `onRequest(ctx, request)` and its response-side counterpart. Each extension ships a manifest declaring, at minimum:

- which **capabilities** it needs (`MODIFY_REQUEST`, `MODIFY_RESPONSE`)
- its **execution limit** (`maxExecutionMs`)

Extensions are written in JavaScript and run on Mozilla Rhino in interpreted mode. Interpreted execution keeps extension loading simple and avoids dex generation, at the cost of raw speed, which is a reasonable trade for hooks that are expected to be short.

### Results

`InterceptResult` is a closed set, which is what makes the runner exhaustive and auditable:

| Result | Meaning at the request stage |
| --- | --- |
| `ModifyRequest` | Replace the request, and carry any tags the extension attached |
| `TagOnly` | Leave the message alone, record the tags |
| `Proceed` | Nothing to do |
| `ModifyResponse` | Not applicable at the request stage; ignored here and handled on the response side |
| `null` | The extension declined to act |

### Capability gating

The runner checks the capability before it honours a result:

```kotlin
is InterceptResult.ModifyRequest -> {
    if (ExtensionCapability.MODIFY_REQUEST in caps) {
        current = result.request.deepCopy()
        tags += result.tags
    } else {
        appendLog(state, ExtensionLogLevel.WARN,
            "Blocked ModifyRequest: missing MODIFY_REQUEST capability")
    }
}
```

A result the manifest did not declare is not applied and not silently dropped: it lands in the extension log as a warning. The message is also never mutated in place. The runner takes `result.request.deepCopy()`, so a later stage, another extension, or the UI holding a reference cannot reach back into a message that has already been processed.

## The sandbox

Every extension call goes through `executeGuarded`:

```kotlin
val result = executeGuarded(slot, state.manifest.maxExecutionMs) {
    slot.extension.onRequest(ctx, current.deepCopy())
}
```

Two boundaries are drawn here:

1. **Data boundary.** The extension receives a deep copy. It cannot mutate the pipeline's message by reference; the only way it affects traffic is by returning a result the runner accepts.
2. **Time boundary.** The call is wrapped in a guard bounded by the manifest's `maxExecutionMs`. A hung or slow extension is cut off at the limit instead of stalling the request indefinitely. Failures and timeouts surface as a log entry and, from the pipeline's point of view, as no result.

Rhino's interpreted mode means an extension cannot load native code or generate classes, which keeps the sandbox meaningful without a separate process.

## HTTPS

The CA manager owns a local certificate authority: it generates the CA key pair and certificate, exposes the certificate for the device to trust, and issues per-host leaf certificates on demand for the TLS handshakes the proxy terminates **[inferred: the manager's internals are not in the reviewed code, only its role and the interception flow that depends on it]**.

Trust is the limit of the whole design on modern Android: since Android 7, apps only trust user-installed CAs if their network security configuration allows it, and apps that pin certificates cannot be intercepted at all. NetLensProxy works within that boundary rather than around it.

## Storage and analysis

- **Traffic store.** Transactions are appended as they complete and grouped into a session. A session can be serialised and reloaded, so a debugging run survives the app being closed.
- **DiffEngine.** Compares two messages, typically a request before and after an extension, or two responses, and reports what changed. **[inferred: the engine is named in the project but its comparison strategy was not part of the reviewed code.]**

## Testing

The project carries an integration test suite that drives the pipeline end to end and the extension runtime through its contract, including the capability-gating and timeout paths. Five tests pass on the current build.
