---
runbook: true
repo: odoo-rpc-sweep
status: paused
type: tool
updated: 2026-12-01
health: unknown
deploy: PyPI trusted publishing on v* tags (https://pypi.org/p/odoo-rpc-sweep); no hosted service
next: review runbook
owner: aiqso
verdict: keep
---

# odoo-rpc-sweep — Runbook

## Purpose

Local CLI that finds integration code still calling Odoo through XML-RPC or JSON-RPC, before Odoo removes those APIs. Point it at a source tree, config/deploy files, or one n8n workflow export. It prints a Markdown, CSV, or JSON report and exits. It only reads files. The README states that nothing is sent anywhere.

Severity, from the README and the module docstring (Odoo 19.0 and 20.0 external-API docs):

| Severity | Meaning |
|---|---|
| `BREAKS-ON-20` | `db`-service calls. Removed in Odoo 20 and Odoo Online 19.1 (fall 2026). |
| `REMOVED-IN-22` | `/xmlrpc/2/common`, `/xmlrpc/2/object`, `/jsonrpc`, and listed client libraries. Scheduled for Odoo 22 (fall 2028) and Online 21.1 (winter 2027). |
| `CHECK` | Likely legacy; a person confirms. Includes a runtime-chosen service, which may be `db`. |

A hit is a candidate. AIQSO maintains the tool and links a fixed-price migration offer. For calls that actually reach an Odoo 19 database, the README names the free store module `aiq_rpc_scanner`. Store modules cannot be installed on Odoo Online; this CLI is the path the README gives for that case.

## Stack

- Python >=3.9, no third-party dependencies. Version `0.1.2` in `src/odoo_rpc_sweep/__init__.py`. License MIT. Author AIQSO (`odoo-apps@aiqso.io`).
- Build backend hatchling. Script `odoo-rpc-sweep` → `odoo_rpc_sweep.sweep:main`. Flags: `path`, `--format {md,csv,json}` (default `md`), `--version`.
- Reads `.py .js .mjs .cjs .ts .php .rb .java .cs .go .sh .json .yml .yaml`, plus `.env` / `.env.*`, `.ini .cfg .conf .toml .properties .tf .tfvars`, `Dockerfile*`, `Containerfile*`. Skips `.git`, `node_modules`, virtualenvs, build output, tool caches, and files over 2 MB.
- Tests: stdlib `unittest`. CI (`.github/workflows/test.yml`) runs Python 3.9, 3.12, and 3.13 on `ubuntu-latest`, then `python -m build` and `twine check`.

## Where it runs

On the machine where you invoke it. This repo names no server, container, or homelab host.

GitHub Actions: `test` on push and pull_request; `release` on tags `v*`. The publish job uses the `pypi` environment (approval required) and PyPI trusted publishing (OIDC). The workflow stores no PyPI token. Environment URL: `https://pypi.org/p/odoo-rpc-sweep`.

## Run / deploy

```bash
pip install odoo-rpc-sweep
odoo-rpc-sweep ./my-integrations
odoo-rpc-sweep ./my-integrations --format csv > sweep.csv
odoo-rpc-sweep ./my-integrations --format json > sweep.json
odoo-rpc-sweep workflow-export.json
pipx run odoo-rpc-sweep .
odoo-rpc-sweep --version
```

Exit `0` = nothing found. Exit `1` = legacy calls found. Exit `3` = path missing, nothing readable, or files skipped and nothing found. Stderr prints `UNKNOWN:`. Exit `3` is never a clean result.

From a checkout of this repo:

```bash
python -m unittest discover -s tests -v
pip install build twine && python -m build && twine check dist/*
```

Release, from the README: bump `__version__`, date `CHANGELOG.md`, then:

```bash
git tag vX.Y.Z && git push origin vX.Y.Z
```

The workflow rejects the tag unless it equals `v` plus `__version__`. Approve the `pypi` environment on that Actions run. The job builds its own `dist/`.

## Health & recovery

Nothing to restart. Whether PyPI, Actions, or https://aiqso.io/odoo-migration answer right now is **unknown**.

- Exit `3`: the path was not a readable tree. Files over 2 MB show up as "not read".
- Exit `0` covers only the files it opened. A secret store or CI variable is invisible. The README says to point it at deploy config as well as code.
- Pattern match only. A URL split across pieces can be missed. Confirm each row in the source. `user:password@` is masked as `***@`.
- This checkout's gitignored `dist/` is an `odoo_rpc_sweep-0.1.0` sdist and wheel. The source version is `0.1.2`. Do not treat that directory as the current release.

CI snippet from the README:

```yaml
- run: pipx run odoo-rpc-sweep .
```

## Current status

`git log --oneline -30` on `main` is seven commits. `main` is `5c0da39`, tracking `origin/main` (`https://github.com/AIQSO/odoo-rpc-sweep.git`). Remote `origin/fix/execute-comments-whitespace` (tip `5fe6deb`, 2026-10-01) is not an ancestor of `main`; its three subjects match the body of `5c0da39` (#3). Newest on `main` is 2026-10-01: **0.1.2** (`5c0da39`, #3) — `execute()` ignores commas inside comments, allows whitespace before `(`, treats `//` as a comment only in C-family files, and treats backtick strings as strings. Same day, **0.1.1** (`9f9ad1b`, #2) started reading config and deploy files and flagging runtime-built endpoints. **0.1.0** is dated 2026-09-30 in `CHANGELOG.md`. Tags `v0.1.0`, `v0.1.1`, and `v0.1.2` are present. That last commit is 61 days before 2026-12-01, so status is paused. The README does not say shipped or live. `pyproject.toml` classifies the package as Beta. There is no `CLAUDE.md`, no `NEXT_SESSION`, and no TODO/FIXME in the tree. No docs directory existed before this file.

Verdict reason: 0.1.2 is the published file scanner (matching tags and a PyPI trusted-publishing workflow) for the Odoo 19–22 RPC removal window the README describes, and the repo has a single purpose worth keeping while development is paused.

## Links

- Repo: https://github.com/AIQSO/odoo-rpc-sweep
- Issues: https://github.com/AIQSO/odoo-rpc-sweep/issues
- PyPI environment URL: https://pypi.org/p/odoo-rpc-sweep
- Fixed-price migration offer (README and `pyproject.toml`): https://aiqso.io/odoo-migration
- Contact: odoo-apps@aiqso.io
- Odoo 19 module named in the README, `aiq_rpc_scanner`: https://apps.odoo.com/apps/modules/19.0/aiq_rpc_scanner
- No Odoo project id is named in this repo (`CLAUDE.md` and `docs/` were absent).
- External API pages cited in the README: https://www.odoo.com/documentation/19.0/developer/reference/external_api.html#migrating-from-xml-rpc-json-rpc and the 20.0 page with the same anchor.
- n8n Odoo node tree cited in the README: https://github.com/n8n-io/n8n/tree/master/packages/nodes-base/nodes/Odoo
