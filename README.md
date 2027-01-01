# project-dash

Research paper dashboard — a personal library of papers with a list, an add/edit
form and a detail view.

Two builds share one model:

- **desktop** — a Blood window (`stages/02_desktop`)
- **Android** — a native APK (`stages/03_android`)

The original Electron implementation lives in `electron/` and is no longer the
main path.

## Where to look

- `AGENTS.md` — the routing table
- `CONTEXT.md` — the picture in one screen
- `stages/01_model/CONTEXT.md` — the shared data layer and screens
- `stages/02_desktop/CONTEXT.md` — the desktop entry
- `stages/03_android/CONTEXT.md` — the Android entry and APK

## Build

```sh
export PATH="$PWD/_shared/toolchain:$PATH"
blood check stages/01_model && blood test stages/01_model
blood build stages/02_desktop/desktop_app.main -o project-dash-desktop
```

## Layout

```
abyss: stages/01_model 02_desktop 03_android
       electron/            the original Electron app
       pkg/                 Blood first-party packages (v0.0.30)
       _shared/             toolchain + build outputs
       PLAN.md              porting notes
```
