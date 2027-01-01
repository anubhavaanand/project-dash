# project-dash — context

One dashboard for academic papers: list, add, edit, view. Two builds from one
model — a desktop window and an Android APK. Everything after this line is
routing; the content lives in the folder it belongs to.

## The sequence

```
stages/01_model      the shared library: schema, SQLite, the screens
stages/02_desktop    desktop entry, 420x760 window        → project-dash-desktop
stages/03_android    Android entry + C23 host             → libpapers.so → papers.apk
```

Each stage has a `CONTEXT.md` stating what it reads, what it does and what it
writes. Read the one you are about to work in.

## Where things live

| Ask | Open |
|---|---|
| what the paper record is, what the table looks like | `stages/01_model/schema.blood` |
| how a query / filter / search works | `stages/01_model/db.blood` |
| the list, form and detail screens | `stages/01_model/ui.blood` |
| how a message changes the model | `stages/01_model/state.blood` |
| how the desktop app starts | `stages/02_desktop/main.blood` |
| how Android starts, and the host C sources | `stages/03_android/` |
| the original Electron implementation | `electron/` |
| the Blood compiler and its packages | `_shared/toolchain/`, `pkg/` |
| the signed APK | `_shared/build/papers.apk` |

## Shape that is not obvious

- **Three packages, one model.** `app` (01) is a library both entries depend on.
  `desktop_app` (02) and `android_app` (03) are thin entries. The compiler only
  lets an entry package open a database layer, which is why the desktop entry is
  its own package rather than a `main` inside `app`.
- **`electron/` is leftover.** It is the app before the port; nothing builds it
  into the desktop binary. Touch it only if that history is in scope.
- **`pkg/` is vendored, not ours.** It is Blood's own library set at v0.0.30.
  Editing it means editing a dependency; prefer a local workaround.
- **`_shared/` is factory, not product.** The compiler and build outputs live
  there so they can be deleted and regenerated.
