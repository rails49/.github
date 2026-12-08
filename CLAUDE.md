# rails49/.github

gate: npx --yes --package renovate -- renovate-config-validator --strict --no-global renovate-config.json

`renovate-config.json` is the Renovate preset every repository that pins
something extends. What it moves and the one-time setup: `docs/PINS.md`.

## Agent skills

The rules every rails49 repository shares are this repository's
`docs/agents/`: `issue-tracker.md`, `triage-labels.md` and `domain.md`.

- Issue tracker: GitHub Issues on rails49/.github, via the `gh` CLI.
- Triage labels: `needs-triage`, `needs-info`, `ready-for-agent`,
  `ready-for-human`, `wontfix`.
- Domain docs: `GLOSSARY.md` and `docs/adr/` at the repo root. What each kind
  of doc holds:
  [ADR-0025](docs/adr/0025-each-fact-has-one-owner-and-an-adr-is-written-after-its-decision-has-run.md).
