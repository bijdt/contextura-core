# Conformance tests

An implementation of contextura-core conforms when it gives the same result for every case in this folder: the
same errors, the same warnings, the same graph. The cases are data (JSON), independent of a language or an
implementation.

Each case is a file `<group>/<name>.json`:

```json
{
  "description": "What the case pins down.",
  "function": "brain.check",
  "input": { "files": { "notes/roof.md": "---\nname: roof\n..." } },
  "expected": { "notes/roof.md": { "errors": ["..."], "warnings": [] } }
}
```

| Function | Input | Expected |
|---|---|---|
| `brain.check` | `files`: path to text (`null` for a file without text, such as an attachment); optional `language` (`en` or `nl`) for the messages | per path with something: `errors` and `warnings` |
| `brain.graph` | `files` | the graph: `nodes`, `edges`, `deadLinks`, `bundles`, `colors` |
| `twin.check` | `twin`: the content of `twin.json` | `errors` |
| `export.validate` | `files`, optional `language` (`en` or `nl`) | `valid`, `findings` (path, kind, severity, text), `counts` |
| `registry.tracks` | `registry` (the content of `projects.json`) and `brain` | the tracks |
| `twin.score` | `log` (the log of `twin.json`), optional `gaps` (the gaps of the brain) | the score: `total`, `layers`, `domains` |
| `app.gallery` | `app`: the content of `app.json` | per app id the gallery fields, with `warnings` for old names |
| `legacy.normalize` | `kind` (a kind of the table under `json`) and `value` | `value` with the new names and `warnings` |
| `tile.read` | `tile`: what the command of a project prints | the tile as the reader keeps it, for project `p` at time 0 (`1970-01-01T00:00:00.000Z`) |
| `tile.check` | `tile` | what the reader would drop, cut short or replace, and the old names; empty when the tile arrives as delivered |
| `persona.scan` | `path` and `text` of a persona note, optional `rules` (the content of `persona-rules.json`) and `recipient` | `refusals`, `warnings` and the `signature` (`null` with a refusal) |
| `persona.crossing` | `data` (`class`, `expires`, `recipients`, `share`, `source`), `recipients`, `day` and optional `never` (it falls under `never` in `bundles.json`) | why a copy may not go to these recipients on that day; empty when it may |
| `workspaces.ownRow` | `catalog`: the text of `workspaces.json` (`null` without the file), `row`: the own row of the workspace | `text` (the catalog with the own row in it), `changed` and `errors` (an invalid catalog stays as it was) |
| `studio.check` | `apps`: per name the content of an `app.yaml` (parsed) of an app with code | per name `true` when it is valid against `studio-app.schema.json` and the two rules the schema cannot express, otherwise `false` |

JSON files at the root (`bundles.json`, `readers.json`, `twin.json`, `brain.json`, `metrics.json`, `workspaces.json`) are text in
`files`; attachments are the paths under `attachments/` and `client/<client>/attachments/`. The check of a brain
depends on the day (no date in the future): the cases use only dates in the past, or a date far in the future.

The messages are English; a case with `language: nl` expects the Dutch translation. The group `legacy` holds the
Dutch names of 0.14 (and the Dutch names of later additions, such as the gallery of `app.json` and the floorplan of
the kit in 0.18), which a reader accepts until 1.0 with a warning per old name (specification, Migration from
0.14).

No case with a real key or token: such a file would itself contain a secret. The detection of secrets is in the
specification (§12) and in the unit tests of the reference implementation.

`conformance.ts` is the runner of the reference implementation: it couples a case to its functions. Another
implementation writes its own runner and compares its result with `expected`.
