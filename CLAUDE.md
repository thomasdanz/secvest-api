# CLAUDE.md

Guidance for AI coding assistants working on this repository. The `README.md` has the layout, the evidence levels and how redaction works; read it first.

## What this is

The specification of the local interfaces of the ABUS Secvest Touch alarm panel: the REST API the official app uses (`openapi.yaml`) and, kept separate, the requests behind the web interface (`openapi-webui.yaml`). The integration [`ha-secvest`](https://github.com/thomasdanz/ha-secvest) is built on it and expected as a sibling checkout at `../ha-secvest`; it copies the fixtures from here.

## Working rules

- Everything in English: specification, docs, code, commits, issues.
- **Facts only:** every operation carries its evidence level (`x-evidence`); a guess is an `assumption`, never presented as observed. What is still unknown goes into `x-open-questions`.
- A new finding updates the specification, the fixtures and `docs/` in the same step, without asking first. Then follow it up in `../ha-secvest`: its docs and the affected issues, and its fixtures with `scripts/sync_fixtures.py` there.
- This repository is public: no installation-specific data (host names, IPs, codes, serial numbers, user, zone or room names), no credentials. `captures/` and `redact.local.json` stay unversioned. No firmware, app binaries or decompiled code.
- Changes go through a branch and a pull request; the maintainer merges.

## Before every commit

```bash
scripts/redact.py --check fixtures openapi.yaml openapi-webui.yaml
```

Also review new fixtures by eye; the rules can't know every field.
