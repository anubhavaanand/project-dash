# 01_model — the paper dashboard library

One job: own the paper record, its SQLite access, and the three screens. Both
entry points (`02_desktop`, `03_android`) depend on this package.

## Inputs

- `../../pkg/` — Blood first-party packages (`ui`, `sql`, `sql.sqlite`), resolved
  through the root `workspace.blood`
- `db_tests.blood` — tests run against an in-memory SQLite database

Do NOT load: the Electron sources in `../../electron/` (leftover), the other
stages' entry files.

## Process

1. `schema.blood` — `Paper` row, `CREATE_SCHEMA`, the four status labels
2. `db.blood` — `initialize`, `all`, `by_id`, `add`, `update`, `set_status`,
   `remove`, `search`, `by_status`, `find`, `count` over `sql` + `sql.sqlite`
3. `ui.blood` — `State`, `Msg`, `draw` (list / form / detail), `on`
4. `state.blood` — `apply`: the desk-side step that also writes to the database
5. `blood test stages/01_model` — the data layer's tests

## Writes

- `State` changes through `draw`/`on`, database rows through `db.blood`

## Check

```sh
blood check stages/01_model
blood test stages/01_model    # 4 tests, in-memory SQLite
```

The schema is byte-identical to the Electron one, so a database written by the
old app still reads here; changing it means changing both.
