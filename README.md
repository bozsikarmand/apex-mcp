**English** · [Magyar](README.hu.md)

# apex-mcp — Oracle APEX MCP server

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://python.org)
[![FastMCP](https://img.shields.io/badge/FastMCP-3.x-green)](https://github.com/jlowin/fastmcp)
[![Oracle APEX](https://img.shields.io/badge/Oracle_APEX-24.2-red)](https://apex.oracle.com)
[![Version](https://img.shields.io/badge/version-0.4.0-orange)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

apex-mcp is a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that lets an AI client build, inspect and modify **Oracle APEX 24.2** applications. It registers **120 tools**, 6 resources and 5 prompts. It works with any MCP client; setup guides exist for Claude, GPT (OpenAI Agents SDK), Gemini CLI, Cursor and VS Code.

## Status

- **Fork** of [TechFernandesLTDA/apex-mcp](https://github.com/TechFernandesLTDA/apex-mcp), package version 0.4.0 (2026).
- Almost all code comes from the upstream project. This fork adds one change (October 2026):
  - the Oracle wallet is now **optional**, so the server can connect to a self-hosted Oracle Database (for example 23ai Free) without mTLS;
  - `is_connected()` no longer pings the database, because idle TCP reaping made it report a false disconnect; `execute()` reconnects when needed;
  - a static security audit in [`audit/`](audit/REPORT.md).

## How it works

The server does not drive the App Builder UI. It generates PL/SQL calls to `wwv_flow_imp_page.*` and `wwv_flow_imp_shared.*`, the same internal API that APEX uses for application import and export, and runs them through the `oracledb` thin driver. No Oracle Instant Client is needed.

```
AI client (Claude / GPT / Gemini / Cursor / VS Code)
        │  MCP (stdio, streamable HTTP or SSE)
        ▼
apex-mcp (FastMCP 3.x, Python 3.11+)
        │  oracledb thin driver (wallet optional)
        ▼
Oracle Database + APEX 24.2
```

Every build follows the same lifecycle:

```
apex_connect() → apex_create_app() → add pages, regions, items … → apex_finalize_app()
```

An `ImportSession` singleton tracks the components created between `apex_create_app` and `apex_finalize_app`, so later tools can refer to earlier regions and pages. For this reason only one import session can be open at a time.

## Features

- **High-level generators**: CRUD pages, dashboards, login page, report page, wizard, modal form, whole app from several tables, ORDS REST endpoints.
- **Fine-grained editing**: pages, regions, items, buttons, processes, dynamic actions, LOVs, authorisation schemes, navigation, application items and processes.
- **Charts and UI blocks**: Oracle JET charts, gauges, funnels, sparklines, KPI cards, and 20 custom HTML/CSS components (hero banner, leaderboard, heatmap grid and others).
- **Inspection**: list and describe apps, pages, regions, items; schema browsing with FK relationship detection; app diff and validation.
- **Safety and operations**: dry-run mode (log PL/SQL without running it), batch mode (one round-trip, rollback on error), `apex_undo_last`, health check (score 0–100), JSON-lines audit log.
- **Localised UI labels**: English, Brazilian Portuguese and Spanish (`APEX_MCP_LOCALE`).
- **Short tool descriptions**: each tool is registered with a one-line description instead of its docstring, which keeps the tool list sent to the client small.

### Tool groups

Tools are tagged by group in [`apex_mcp/server.py`](apex_mcp/server.py).

| Group | Count | Examples |
|---|---:|---|
| connection | 3 | `apex_connect`, `apex_run_sql`, `apex_status` |
| app | 8 | `apex_create_app`, `apex_finalize_app`, `apex_export_app`, `apex_undo_last` |
| page | 2 | `apex_add_page`, `apex_list_pages` |
| component | 5 | `apex_add_region`, `apex_add_item`, `apex_add_button` |
| inspect | 17 | `apex_get_app_details`, `apex_update_region`, `apex_copy_page`, `apex_diff_app` |
| shared | 5 | `apex_add_lov`, `apex_add_auth_scheme`, `apex_add_nav_item` |
| schema | 3 | `apex_list_tables`, `apex_describe_table`, `apex_detect_relationships` |
| generator | 7 | `apex_generate_crud`, `apex_generate_dashboard`, `apex_generate_from_schema` |
| javascript | 3 | `apex_add_page_js`, `apex_add_global_js`, `apex_generate_ajax_handler` |
| validation | 3 | `apex_add_item_validation`, `apex_add_item_computation`, `apex_validate_app` |
| visual | 7 | `apex_add_jet_chart`, `apex_add_gauge`, `apex_generate_analytics_page` |
| chart | 10 | `apex_add_stacked_chart`, `apex_add_pareto_chart`, `apex_add_bubble_chart` |
| ui | 20 | `apex_add_hero_banner`, `apex_add_kpi_row`, `apex_add_heatmap_grid` |
| advanced | 13 | `apex_add_interactive_grid`, `apex_add_master_detail`, `apex_add_faceted_search` |
| devops | 5 | `apex_generate_rest_endpoints`, `apex_export_page`, `apex_begin_batch` |
| setup | 7 | `apex_check_permissions`, `apex_health_check`, `apex_get_audit_log` |
| user | 2 | `apex_create_user`, `apex_list_users` |

Resources: `apex://config`, `apex://session`, `apex://schema/tables`, `apex://schema/tables/{table_name}`, `apex://apps`, `apex://apps/{app_id}`.
Prompts: `create_crud_app`, `create_dashboard_app`, `create_full_app_from_schema`, `inspect_existing_app`, `add_rest_api`.

## Layout

```
apex_mcp/
├── server.py       FastMCP server, tool/resource/prompt registration, CLI
├── db.py           ConnectionManager: reconnect, dry-run, batch
├── session.py      ImportSession (components of the app being built)
├── ids.py          unique component IDs
├── templates.py    Universal Theme 42 template IDs
├── themes.py, palette.py, i18n.py
├── audit.py        audit log (JSON lines)
├── validators.py, guards.py, exceptions.py, utils.py, config.py
└── tools/          17 tool modules
tests/              pytest suite (unit and integration)
demos/              build scripts for upstream demo apps (100, 200–209)
docs/               per-client setup guides (English and Hungarian)
audit/              security audit of this fork
```

## Requirements

- Python 3.11 or later
- `fastmcp` ≥ 3.0.0, `oracledb` ≥ 2.0.0
- Oracle Database with **APEX 24.2** (Universal Theme 42). Upstream used Autonomous Database 23ai with an mTLS wallet; the wallet is optional in this fork.
- A schema with the grants APEX import needs (`apex_check_permissions` reports missing ones).

## Installation

```bash
git clone https://github.com/bozsikarmand/apex-mcp.git
cd apex-mcp
pip install -e ".[dev]"
```

## Configuration

Configuration comes from environment variables, normally set in the client's MCP config. Copy [`.mcp.json.example`](.mcp.json.example) to `.mcp.json` (ignored by Git) for Claude Code. `config.py` warns about missing variables but does not stop, so unit tests run without a database.

| Variable | Purpose |
|---|---|
| `ORACLE_DB_USER`, `ORACLE_DB_PASS` | database schema and password |
| `ORACLE_DSN` | connect string or TNS alias |
| `ORACLE_WALLET_DIR`, `ORACLE_WALLET_PASSWORD` | wallet for mTLS (optional) |
| `APEX_WORKSPACE_ID`, `APEX_WORKSPACE_NAME`, `APEX_SCHEMA` | target APEX workspace and parsing schema |
| `APEX_MCP_LOCALE` | label language: `en` (default), `pt-br`, `es` |
| `APEX_MCP_AUDIT_DIR` | audit log directory (default `~/.apex_mcp`) |
| `MCP_TRANSPORT`, `MCP_HOST`, `MCP_PORT`, `MCP_PATH` | transport settings; CLI flags take priority |

Client guides: [Claude](docs/setup-claude.md) · [GPT](docs/setup-gpt.md) · [Gemini](docs/setup-gemini.md) · [Cursor](docs/setup-cursor.md) · [VS Code](docs/setup-vscode.md) · [ZAI](docs/setup-zai.md). Example configs are in `.cursor/`, `.gemini/` and `.vscode/`.

## Running

```bash
python -m apex_mcp                                    # stdio (default)
apex-mcp --transport streamable-http --port 8000      # http://127.0.0.1:8000/mcp
apex-mcp --transport sse --port 9000                  # http://127.0.0.1:9000/sse
```

Use stdio for local clients. Use streamable HTTP for the OpenAI Agents SDK or remote clients.

## Tests

```bash
pytest tests/ -v -m "not integration"   # unit tests, no database
pytest tests/ -v                        # also integration tests (live Oracle + env vars)
```

## Limitations and security

- **One import session at a time.** For several users, run separate server instances on different ports.
- **No authentication on the HTTP and SSE transports.** The default bind address is `127.0.0.1`; keep it local or put an authenticating reverse proxy in front.
- **`apex_run_sql` runs any SQL**, including DML and DDL, with the configured schema's rights. Use a schema with limited grants.
- **APEX 24.2 only.** The internal import API is version-specific.

The audit in [`audit/REPORT.md`](audit/REPORT.md) lists these and other findings with a remediation plan. The remediation is not implemented.

## Troubleshooting

| Error | Likely cause |
|---|---|
| `ORA-12541: no listener` | `ORACLE_DSN` is wrong |
| `ORA-28759: failure to open file` | `ORACLE_WALLET_DIR` does not contain the wallet files |
| `DPY-6005: cannot connect to database` | wrong credentials or wallet password |
| `ORA-20987: APEX - Application not found` | wrong app ID or `APEX_WORKSPACE_ID` |
| `404 Not Found` at `/` over HTTP | the endpoint is `/mcp` (or the value of `--path`) |

## Licence

MIT, see [LICENSE](LICENSE). Copyright © 2026 TechFernandes.

## Authors

- Original project: TechFernandes ([TechFernandesLTDA/apex-mcp](https://github.com/TechFernandesLTDA/apex-mcp)).
- Fork changes (optional wallet, connection check, security audit): Armand Viktor Bozsik.
