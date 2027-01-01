# 02_desktop — the desktop entry

One job: open the SQLite file, run the window loop, and wire the model's
messages to the database.

## Inputs

- `../01_model/` — the `app` package (schema, db, screens, state step)
- `../../pkg/` — `ui`, `sql`, `sql.sqlite` through the root `workspace.blood`

Do NOT load: `../03_android/` (a different entry), `../../electron/` (leftover).

## Process

1. `main.blood` — `provide { sql.sqlite.Open(DB_PATH, .{}) ... }`, create the table,
   reload the list, then `ui.run` with `app.draw` and `app.apply`
2. The database sits at `research-papers.db` beside the working directory

## Writes

- `project-dash-desktop` when built with:

```sh
blood build stages/02_desktop/desktop_app.main -o project-dash-desktop
```

## Check

```sh
blood check stages/02_desktop
```

The window needs the wgpu-native v29 renderer on Linux; without it `ui.run`
returns 2 after the database is created.
