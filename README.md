# NetLensProxy

**An HTTPS interception proxy for Android: capture, pause, edit and replay the traffic your apps send, from the phone itself.**

NetLensProxy is an on-device debugging proxy in the spirit of Burp Suite. It sits between the apps on an Android device and the internet, decrypts HTTPS with a local certificate authority, and gives you a live view of every request and response. Requests can be paused mid-flight, rewritten by hand, or transformed by small JavaScript extensions you write yourself.

## What it does

- **Captures traffic.** A local proxy records HTTP/1.1 and HTTP/2 exchanges into a transaction log you can browse and save as a session.
- **Decrypts HTTPS.** A local CA manager generates a certificate authority, installs the leaf certificate for the host being intercepted, and signs on the fly.
- **Lets you interfere.** Manual intercept pauses matching requests so you can edit the method, URL, headers or body and forward them, or drop them entirely.
- **Extends itself.** JavaScript extensions hook the request and response stages, so repeated edits become rules instead of manual work.
- **Compares.** A diff engine lines up two messages so header and body changes are visible instead of guessed at.

## Features

| Area | What's there |
| --- | --- |
| Request pipeline | OkHttp-based, HTTP/1.1 and HTTP/2, request and response hooks |
| HTTPS | Local CA manager, per-host certificates, install flow |
| Manual intercept | Pause on match, edit and forward, or drop; host-scope rules decide what gets caught |
| Extensions | JavaScript on Mozilla Rhino (interpreted, no dex), request and response stages |
| Capability gating | Extensions must declare `MODIFY_REQUEST` / `MODIFY_RESPONSE` before they can change a message; anything else is logged and ignored |
| Sandbox | Every extension gets a deep copy of the message and a hard time limit; a slow or throwing extension is contained |
| Storage | Transaction records with session serialisation and reload |
| Analysis | DiffEngine for comparing requests and responses |
| Tests | Integration test suite covering the pipeline and extension runtime (5 passing) |

## Architecture

The project is a two-module Gradle build.

```
NetLensProxy/
├── proxy-core/   the engine: proxy server, pipeline, extensions, CA, store, diff
└── app/          Android UI: traffic list, intercept console, extension editor, settings
```

`proxy-core` has no Android UI dependencies and holds everything that decides what happens to a message. `app` wires it to Compose screens and owns the foreground service lifecycle.

The request path, in order:

1. **Capture.** The proxy accepts a client connection and parses the raw request into a `ProxyHttpRequest`.
2. **Request hooks.** Enabled extensions run against the request inside the sandbox.
3. **Manual intercept.** If interception is on and the host matches the scope, the request pauses until a decision arrives: forward (optionally edited), drop, or forward the stored response.
4. **Upstream.** The request goes out through OkHttp over HTTP/1.1 or HTTP/2.
5. **Response hooks.** Enabled extensions run against the response.
6. **Record.** The exchange is written as an `HttpTransactionRecord` with an id, timings, tags from extensions, and any manual edits flagged.

A fuller walkthrough, including the extension lifecycle and the capability model, is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Tech stack

- **Kotlin** with coroutines and `StateFlow` for proxy state
- **Gradle** multi-module build (`:proxy-core`, `:app`)
- **OkHttp** for the upstream client
- **Mozilla Rhino** for JavaScript extensions, interpreted mode
- **Android SDK** with Jetpack Compose for the UI

## Install

The debug build is published on the [Releases](../../releases) page as `NetLensProxy-v1.0.0-debug.apk`.

1. Download the APK to the device.
2. Allow installs from your file manager when Android asks.
3. Open NetLensProxy, start the proxy, and install the generated CA certificate when prompted.
4. Point the device (or a single app) at the proxy, and traffic starts appearing in the list.

**Walkthrough video (2 min):** [NetLensProxy walkthrough](https://github.com/Bodkmu/NetLensProxy/releases/download/v1.0.0/NetLensProxy-walkthrough-v1.0.0.mp4) covers the same steps: install the APK, install the CA certificate, start the proxy, point the device at it, intercept and edit a request, and read the traffic list. It is a narrated walkthrough, and the frames are illustrations of each step rather than a screen recording of the app running.

HTTPS interception needs the CA trusted on the device. On Android 7 and later, apps only trust user certificates if their network security config allows it, so apps that pin certificates or ship a strict config will not be decryptable. That is a platform rule, not a proxy bug.

> Use NetLensProxy only on devices and apps you own or have written permission to test.

## Status

**v1.0.0: working debug build.** The app builds, runs, intercepts and records traffic, and the integration test suite passes.

**The source is not in this repository yet.** The project was built in Google Antigravity, and exporting the full Gradle project is still pending; what is published today is the built APK plus this documentation. The complete source tree will be pushed here as soon as it is exported, in a commit that keeps this README's history intact. Nothing in this repository is generated placeholder code: the repo carries the build and the docs until the source lands.

## Roadmap

- [ ] Publish the full Antigravity project source
- [ ] Request repeater for replaying and fuzzing a captured request
- [ ] WebSocket frame inspection
- [ ] Search and filter across a session
- [ ] HAR import and export
- [ ] Extension API reference with example scripts

## How this was built

I designed and directed this app and built it with AI-assisted development in Google Antigravity: I wrote the commands and prompts that drove the build, made the architecture calls (pipeline order, capability model, sandbox boundary, Rhino over a dex-based engine), and reviewed what came back. The code is AI-assisted. The design and the decisions behind it are mine.

## License

MIT. See [LICENSE](LICENSE).
