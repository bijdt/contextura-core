# contextura-core: instructions for agents

This public repository holds the open standard contextura-core: the specification (`specification.md`), the JSON
Schemas (`schema/`), the conformance cases (`conformance/`), the translation table of 0.15 (`migration/`), the
house style (`design/`), the site at https://schema.contextura.io (`docs/`) and the audit reports (`audits/`).
Everything here is public: no secrets, no personal data, no names of clients or people, no local paths and no
references to internal repositories or notes.

## How the content changes

- Until version 1.0 the specification, the schemas and the conformance cases are maintained together with the
  reference implementation and copied here as one version. Do not edit them here by hand: a change made only here
  drifts from the implementation that produces the expected results of the cases.
- Each version of the specification states its number and date at the top; the README names the same version.
- A published schema version never changes. A schema is published as `docs/<name>/<version>.json` at the URL of its
  `$id`, and `docs/index.html` lists it. A change that makes a valid file invalid is a new version.
- The house style in `design/` is maintained here, not copied from the implementation. It has its own version in
  `design/VERSION`, also at the top of `tokens.json`, `contextura.css` and the example pages; `tokens.json` and
  `contextura.css` carry the same values. A released version never changes: a changed token, class or part is a new
  version. A release is tagged `design-<version>` and copied to `docs/design/<version>/`, which `docs/index.html`
  lists; tag and publish only when the owner asks.
- The conformance cases are data. A new case or a changed expected result comes with the change to the
  specification that explains it.
- `node checks/check.mjs` checks the rules above that hold between files and runs on every pull request
  (`.github/workflows/check.yml`, tests in `checks/check.test.mjs`). Run it before you open a pull request.
- A pull request describes its change in its own fragment `changelog.d/<slug>.md` and changes no version number; a
  release, made only when the owner asks, merges the fragments into `CHANGELOG.md` and numbers them.
- An audit report goes to `audits/audit-<date>.md`, never to `docs/`: everything in `docs/` is served on the site,
  and the site holds only the standard.
- `PLAN.md` holds the steps, the decisions and the backlog of this repository, in the same public terms as the rest.

## Git

- `main` is protected: every change goes through a pull request, and the owner merges it. Never push to `main`
  directly, never force-push, never delete `main`.
- Open the pull request as a draft, mark it ready with `gh pr ready` when it is complete, and leave it open for
  review. Do not merge your own pull request, with one exception:
  a pull request that touches only `PLAN.md` and files in `changelog.d/` may be merged by whoever opened it, once the
  checks have passed.
- A new version of the specification (its number at the top, the README, a tag) is released only when the owner asks
  for it.
- Commits use the identity configured in this clone (the organization), never a personal name. Commit messages and
  pull requests are in English, like the rest of the repository.
