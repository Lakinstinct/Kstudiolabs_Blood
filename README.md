# KStudio Labs in Blood

KStudio Labs as a native Windows desktop app written in [Blood](https://github.com/anomalyco/blood)
([blood-lang.org](https://blood-lang.org/)), one of the two desktop builds of the same app. The other
is the Rust build; the web build is the web build and is not a third app.

`SPEC.md` is the shared spec both desktop builds are measured against: same window, same rows, same
job list and log, same behaviour when a job runs, fails or times out.

## Install Blood

The compiler version this project uses is pinned in `blood.version` (currently 0.0.26). Install that
version, not `latest`.

Windows 10/11 x86-64 (experimental upstream, which is what this project tests):

```powershell
# download the release archive for the pinned version and put blood.exe on PATH
$ver = (Get-Content blood.version).Trim()
Invoke-WebRequest "https://github.com/anomalyco/blood/releases/download/v$ver/blood-$ver-windows-x86_64.zip" -OutFile blood.zip
Expand-Archive blood.zip -DestinationPath .\blood
$env:PATH = "$PWD\blood;$env:PATH"
blood --version
```

Native builds need Clang 16 or newer with `lld-link`, Visual Studio Build Tools with the C++ desktop
workload, and a Windows 10/11 SDK. `docs/windows-bootstrap.md` in the Blood repo covers the full
toolchain and the upstream installer (`tools/install/install.ps1`).

macOS (Apple Silicon) and Linux x86-64 use the same release archive scheme with the matching
`macos-arm64` / `linux-x86_64` archive, or `https://blood-lang.org/install.sh`.

## Run it

```powershell
blood check
blood lint
blood test
blood build kstudio_labs_blood.main -o app.exe
.\app.exe
```

`ui` and `ui.app` are declared dependencies, fetched by `blood` from the Blood package set; they are
not vendored here. Blood refuses `allow_ffi`/`allow_callbacks` on a path dependency, and the UI
package needs both, so the deps stay declared.

## CI

`.github/workflows/ci.yml` runs on every push to `main`:

- `check`: installs the pinned Blood, then `blood check` and `blood lint`.
- `window`: builds `app.exe`, opens the real window, fails if the app exited early, captures the
  screen to `window.png` and uploads it as the `window-proof` artifact.

A green run is not proof of a working app on its own; the window artifact is.

## State

- Step 1, a Blood window that opens on Windows and can be screenshotted: not proven yet.
- Step 2, the Labs shell from `SPEC.md`: the layout is written and checks clean locally; unproven
  visually until a Windows run captures it.
- Step 3, one working job end to end: not started. The models are the real risk: the current app runs
  ONNX and MediaPipe as WebAssembly, so a Blood build needs a native route (ONNX Runtime through
  FFI, a WASM runtime, or a native port).

Nothing here touches `kstudio-model-lab` or any production site.
