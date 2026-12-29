# kstudio-labs-blood

KStudio Labs as a native desktop app written in [Blood](https://github.com/anomalyco/blood)
(blood-lang.org), one of two desktop builds of the same app. The other is the Rust build; the
web build is the web build and is not a third app.

`SPEC.md` is the shared spec both desktop builds are measured against.

## State

- Step 1, a Blood window that opens on Windows and can be screenshotted: not proven yet. This
  repo starts with the compiler pinned in `blood.version`, the `ui` and `ui.app` dependencies
  declared, a minimal window, and `.github/workflows/windows-proof.yml`, which installs that
  pinned Blood on a Windows runner, builds, opens the window and captures it.
- Step 2, the Labs shell from `SPEC.md`; step 3, one working job end to end.

Nothing here touches `kstudio-model-lab` or any production site. Windows is the target.

## Build

```powershell
blood check
blood lint
blood build kstudio_labs_blood.main -o app.exe
.\app.exe
```
