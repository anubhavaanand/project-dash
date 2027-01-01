# project-dash

Research paper dashboard. Started as an Electron app, now a Blood port that
builds a desktop binary and an Android APK.

Read `CONTEXT.md` for the full picture. This file only routes.

| Where | What it is | Go here for |
|---|---|---|
| `stages/01_model/` | Paper schema, SQLite layer, the four screens — the shared library | changing the data model or a screen |
| `stages/02_desktop/` | Desktop entry: window loop, SQLite file | running it on a desktop |
| `stages/03_android/` | Android entry + the C23 host, built to `libpapers.so` | the APK, the Android surface |
| `electron/` | The original Electron app (leftover, no longer the main path) | the app before the port |
| `_shared/toolchain/` | Blood 0.0.30 for linux-x86_64 | compiling anything |
| `pkg/` | Blood's first-party packages (vendored, v0.0.30) | Blood library sources |
| `_shared/build/papers.apk` | The signed APK | testing the Android build |
| `PLAN.md` | Planning notes from the port (historical) | why the port looks like this |

## Build

```sh
export PATH="$PWD/_shared/toolchain:$PATH"
blood check stages/01_model && blood test stages/01_model
blood check stages/02_desktop && blood check stages/03_android
blood build stages/02_desktop/desktop_app.main -o project-dash-desktop
ANDROID_NDK_HOME=~/Android/Sdk/ndk/28.2.13676358 \
  blood build stages/03_android/android_app.android_open --emit cdylib --target android-arm64 -o libpapers.so
```

`workspace.blood` at the root lists the three stages as members. Keep it in step
when a stage moves.

## Limits worth knowing before you edit

- On Android the list does not load and writes do not persist: the host never
  hands `activity->internalDataPath` to the app, so no writable DB path exists.
- The Linux desktop window needs the wgpu-native v29 renderer; this machine has
  none, so `ui.run` exits with code 2 (the DB still gets created).
- Blood is pre-alpha: no back-compat promise across versions.
