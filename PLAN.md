# project-dash → Android APK on Blood — Step 1 & 2

**Date:** 2027-01-01
**Author:** anubhavanand

## Step 1 — egm brainstorm (what the repo actually is)

`project-dash` is **not** an Android/APK project. It is an Electron desktop app:

- `package.json` → `main: src/main/electron.ts`, scripts `electron .` / `tsc`
- 5 TSX components + 3 TS files, ~1,000 LOC; SQLite via `better-sqlite3`
- `nodeIntegration: true`, `contextIsolation: false` in the BrowserWindow

It is also currently **non-runnable**, independent of any rewrite:

| Defect | Evidence |
|---|---|
| `preload.js` referenced but never created | `src/main/electron.ts:289` |
| `public/index.html` has no `<script>` — React never mounts, blank window | `public/index.html:1-14` |
| `main` points at a `.ts` file; `build` emits to `dist/` | `package.json:86,89` |
| `updatePaper` builds `SET ${fields}` from object keys; empty patch → `SET  WHERE id=` | `src/main/database.ts:223-235` |
| Filter applied twice (server then client) | `Dashboard.tsx` `handleFilter` + `getFilteredPapers` |

## Step 2 — Blood: can we use it here?

Yes for the language, **no for the APK packaging step yet.**

| Fact | Source |
|---|---|
| Target exists: `android-arm64` → `aarch64-unknown-linux-android28`, emit `exe/cdylib/staticlib/dylib/ir` | `docs/targets.md` |
| Needs `ANDROID_NDK_HOME`/`ANDROID_HOME`; NDK 27 + 28 are installed, `clang` present | local probe |
| Blood has an Android UI kit: `pkg/ui/android` (native-activity, GPU-drawn) | repo tree |
| Blood has its own SQLite: `bsqlite`, plus `sql`/`sql.sqlite` packages | README |
| Blood is pre-alpha, no 1.0 compatibility promise | README warning |
| `blood` compiler is **not installed** on this machine | local probe |

What that means concretely:

1. **UI must be rewritten.** React/TSX does not run on Android under Blood. `pkg/ui` is a
   native-activity renderer — components, state, and event handlers get re-authored in Blood
   (roughly: `ui.Box`, `ui.kit.*`, a `Msg` enum + `on(mut s, move msg, cmds)`).
2. **Data layer must be rewritten.** `better-sqlite3` is a Node native module and cannot load on
   Android. Blood's `bsqlite` replaces it — schema and queries port almost 1:1.
3. **The APK is manual.** The repo has no gradle project and no `.apk` emit target. Getting a
   real `.apk` means hand-assembling: `AndroidManifest.xml`, `res/`, a native-activity shim, then
   `aapt2` + `d8` + `apksigner` from the installed build-tools. This is a day of build glue, not a flag.
4. **Compiler must be installed** (pin a version; pre-alpha changes fast).

## Proposed plan

**Phase 0 — Blood toolchain (1 step, but needs your go-ahead)**
- Install `blood` (`curl -fsSL https://blood-lang.org/install.sh | sh`), pin version
- Verify with a hello-world target build for `android-arm64`

**Phase 1 — Port the app**
- `src/main/database.blood`: schema + CRUD + search/filter via `sql` / `sql.sqlite`
- `src/ui/*.blood`: list view, add-form, detail view, edit — matching the four existing screens
- Keep the 4 `PaperStatus` values and all 8 fields (title, authors, journal, year, status,
  deadline, notes, tags, url)

**Phase 2 — APK packaging**
- Native-activity host (`pkg/ui/android/host`) + `AndroidManifest.xml`
- `aapt2` → `d8` → `apksigner` script producing `project-dash.apk`
- Install with `adb` on a device/emulator if one is attached

**Phase 3 — verify**
- `blood test` for the data layer (pure logic, no device needed)
- `adb install` + launch, add a paper, edit it, delete it

**Fallback if Blood's APK glue fights us:** Flutter is installed on this machine
(`/home/anubhavanand/.local/opt/flutter`, Dart + gradle + full APK path) and would ship the same
screens in an afternoon. Say the word and I'll switch.

## Open question for you

The repo also has the five defects listed above. Do you want them fixed **as part of the port**
(the data-layer ones come along for free), or should the port reproduce the current behaviour
exactly and leave them alone?

---

## Status (2027-01-01)

| Artefact | State |
|---|---|
| `blood/app/` — schema, data layer, UI, desktop entry | `blood check app` ok |
| `blood/app/db_tests.blood` — 4 tests, in-memory SQLite | 4/4 pass |
| `blood/android_app/` — the four `AndroidApp.h` exports + C23 host | builds to `libpapers.so` for `android-arm64` |
| `papers.apk` — 1.1 MB, arm64-v8a, signed, aligned | `apksigner verify` ok |
| desktop binary `project-dash-desktop` | builds; opens the DB and creates the `papers` table |

Open: on Android the list is not loaded and writes are not persisted (no
writable data path is wired into the app yet), and the Linux desktop window
needs the wgpu-native v29 renderer, which this machine lacks.
