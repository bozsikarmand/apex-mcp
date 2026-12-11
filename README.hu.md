[English](README.md) · **Magyar**

# apex-mcp — Oracle APEX MCP-szerver

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://python.org)
[![FastMCP](https://img.shields.io/badge/FastMCP-3.x-green)](https://github.com/jlowin/fastmcp)
[![Oracle APEX](https://img.shields.io/badge/Oracle_APEX-24.2-red)](https://apex.oracle.com)
[![Version](https://img.shields.io/badge/version-0.4.0-orange)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

Az apex-mcp egy [Model Context Protocol (MCP)](https://modelcontextprotocol.io) szerver, amelyen keresztül egy MI-kliens **Oracle APEX 24.2** alkalmazásokat hozhat létre, vizsgálhat és módosíthat. **120 eszközt**, 6 erőforrást és 5 promptot regisztrál. Bármely MCP-klienssel működik; telepítési útmutató a Claude-hoz, a GPT-hez (OpenAI Agents SDK), a Gemini CLI-hez, a Cursorhoz és a VS Code-hoz készült.

## Állapot

- A [TechFernandesLTDA/apex-mcp](https://github.com/TechFernandesLTDA/apex-mcp) projekt **forkja**, csomagverzió: 0.4.0 (2026).
- A kód szinte teljes egészében az eredeti projektből származik. A fork egy módosítást tartalmaz (2026. október):
  - az Oracle wallet **opcionális** lett, így a szerver mTLS nélkül is csatlakozhat saját üzemeltetésű Oracle Database-hez (például 23ai Free);
  - az `is_connected()` már nem pingeli az adatbázist, mert a tétlen TCP-kapcsolatok lezárása miatt tévesen bontott kapcsolatot jelzett; az `execute()` szükség esetén újracsatlakozik;
  - statikus biztonsági audit az [`audit/`](audit/REPORT.md) mappában.

## Működés

A szerver nem az App Builder felületét vezérli. `wwv_flow_imp_page.*` és `wwv_flow_imp_shared.*` PL/SQL-hívásokat állít elő – ugyanazt a belső API-t, amelyet az APEX az alkalmazások importjához és exportjához használ –, és ezeket az `oracledb` thin driverrel futtatja. Oracle Instant Client nem szükséges.

```
MI-kliens (Claude / GPT / Gemini / Cursor / VS Code)
        │  MCP (stdio, streamable HTTP vagy SSE)
        ▼
apex-mcp (FastMCP 3.x, Python 3.11+)
        │  oracledb thin driver (wallet opcionális)
        ▼
Oracle Database + APEX 24.2
```

Minden építés ugyanazt az életciklust követi:

```
apex_connect() → apex_create_app() → oldalak, régiók, elemek hozzáadása … → apex_finalize_app()
```

Egy `ImportSession` singleton követi az `apex_create_app` és az `apex_finalize_app` között létrehozott komponenseket, így a későbbi eszközök hivatkozhatnak a korábbi régiókra és oldalakra. Emiatt egyszerre csak egy importmunkamenet lehet nyitva.

## Funkciók

- **Magas szintű generátorok**: CRUD-oldalak, dashboardok, bejelentkezési oldal, riportoldal, varázsló, modális űrlap, teljes alkalmazás több táblából, ORDS REST-végpontok.
- **Részletes szerkesztés**: oldalak, régiók, elemek, gombok, folyamatok, dinamikus akciók, LOV-k, jogosultsági sémák, navigáció, alkalmazásszintű elemek és folyamatok.
- **Diagramok és UI-blokkok**: Oracle JET diagramok, mérőórák, tölcsérdiagramok, sparkline-ok, KPI-kártyák, valamint 20 egyedi HTML/CSS-komponens (hero banner, ranglista, hőtérkép-rács és mások).
- **Vizsgálat**: alkalmazások, oldalak, régiók, elemek listázása és leírása; sémaböngészés idegenkulcs-kapcsolatok felismerésével; alkalmazás-összehasonlítás és -validálás.
- **Biztonság és üzemeltetés**: dry-run mód (a PL/SQL naplózása futtatás nélkül), batch mód (egy körút, hiba esetén visszagörgetés), `apex_undo_last`, állapotellenőrzés (0–100 pontszám), JSON Lines formátumú auditnapló.
- **Lokalizált UI-feliratok**: angol, brazíliai portugál és spanyol (`APEX_MCP_LOCALE`).
- **Rövid eszközleírások**: minden eszköz egysoros leírással van regisztrálva a docstring helyett, így a kliensnek küldött eszközlista kicsi marad.

### Eszközcsoportok

Az eszközök csoportcímkéi az [`apex_mcp/server.py`](apex_mcp/server.py) fájlban vannak.

| Csoport | Darab | Példák |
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

Erőforrások: `apex://config`, `apex://session`, `apex://schema/tables`, `apex://schema/tables/{table_name}`, `apex://apps`, `apex://apps/{app_id}`.
Promptok: `create_crud_app`, `create_dashboard_app`, `create_full_app_from_schema`, `inspect_existing_app`, `add_rest_api`.

## Felépítés

```
apex_mcp/
├── server.py       FastMCP-szerver, eszközök/erőforrások/promptok regisztrálása, CLI
├── db.py           ConnectionManager: újracsatlakozás, dry-run, batch
├── session.py      ImportSession (az épülő alkalmazás komponensei)
├── ids.py          egyedi komponensazonosítók
├── templates.py    Universal Theme 42 sablonazonosítók
├── themes.py, palette.py, i18n.py
├── audit.py        auditnapló (JSON Lines)
├── validators.py, guards.py, exceptions.py, utils.py, config.py
└── tools/          17 eszközmodul
tests/              pytest-tesztek (unit és integrációs)
demos/              az eredeti projekt demóalkalmazásainak építőszkriptjei (100, 200–209)
docs/               kliensenkénti telepítési útmutatók (angolul és magyarul)
audit/              a fork biztonsági auditja
```

## Követelmények

- Python 3.11 vagy újabb
- `fastmcp` ≥ 3.0.0, `oracledb` ≥ 2.0.0
- Oracle Database **APEX 24.2**-vel (Universal Theme 42). Az eredeti projekt Autonomous Database 23ai-t használt mTLS wallettel; ebben a forkban a wallet opcionális.
- Olyan séma, amely rendelkezik az APEX-importhoz szükséges jogosultságokkal (a hiányzókat az `apex_check_permissions` jelzi).

## Telepítés

```bash
git clone https://github.com/bozsikarmand/apex-mcp.git
cd apex-mcp
pip install -e ".[dev]"
```

## Konfiguráció

A beállítások környezeti változókból jönnek, amelyeket általában a kliens MCP-konfigurációja ad át. Claude Code esetén másold a [`.mcp.json.example`](.mcp.json.example) fájlt `.mcp.json` néven (a Git figyelmen kívül hagyja). A `config.py` figyelmeztet a hiányzó változókra, de nem áll le, így a unit tesztek adatbázis nélkül is futnak.

| Változó | Szerep |
|---|---|
| `ORACLE_DB_USER`, `ORACLE_DB_PASS` | adatbázisséma és jelszó |
| `ORACLE_DSN` | kapcsolódási sztring vagy TNS-alias |
| `ORACLE_WALLET_DIR`, `ORACLE_WALLET_PASSWORD` | wallet mTLS-hez (opcionális) |
| `APEX_WORKSPACE_ID`, `APEX_WORKSPACE_NAME`, `APEX_SCHEMA` | cél APEX-munkaterület és parsing séma |
| `APEX_MCP_LOCALE` | feliratok nyelve: `en` (alapértelmezett), `pt-br`, `es` |
| `APEX_MCP_AUDIT_DIR` | auditnapló könyvtára (alapértelmezés: `~/.apex_mcp`) |
| `MCP_TRANSPORT`, `MCP_HOST`, `MCP_PORT`, `MCP_PATH` | transzportbeállítások; a CLI-kapcsolók elsőbbséget élveznek |

Kliensútmutatók: [Claude](docs/setup-claude.hu.md) · [GPT](docs/setup-gpt.hu.md) · [Gemini](docs/setup-gemini.hu.md) · [Cursor](docs/setup-cursor.hu.md) · [VS Code](docs/setup-vscode.hu.md) · [ZAI](docs/setup-zai.hu.md). Mintakonfigurációk a `.cursor/`, `.gemini/` és `.vscode/` mappában találhatók.

## Futtatás

```bash
python -m apex_mcp                                    # stdio (alapértelmezett)
apex-mcp --transport streamable-http --port 8000      # http://127.0.0.1:8000/mcp
apex-mcp --transport sse --port 9000                  # http://127.0.0.1:9000/sse
```

Helyi kliensekhez a stdio, az OpenAI Agents SDK-hoz vagy távoli kliensekhez a streamable HTTP való.

## Tesztek

```bash
pytest tests/ -v -m "not integration"   # unit tesztek, adatbázis nélkül
pytest tests/ -v                        # integrációs tesztekkel együtt (élő Oracle + környezeti változók)
```

## Korlátok és biztonság

- **Egyszerre egy importmunkamenet.** Több felhasználóhoz külön szerverpéldányokat kell futtatni különböző portokon.
- **A HTTP és SSE transzport nem hitelesít.** Az alapértelmezett cím `127.0.0.1`; maradjon helyi, vagy kerüljön elé hitelesítő reverse proxy.
- **Az `apex_run_sql` bármilyen SQL-t lefuttat**, DML-t és DDL-t is, a beállított séma jogaival. Korlátozott jogú sémát érdemes használni.
- **Csak APEX 24.2.** A belső import-API verziófüggő.

Az [`audit/REPORT.md`](audit/REPORT.md) ezeket és további megállapításokat sorol fel javítási tervvel. A javítások nincsenek megvalósítva.

## Hibaelhárítás

| Hiba | Valószínű ok |
|---|---|
| `ORA-12541: no listener` | hibás `ORACLE_DSN` |
| `ORA-28759: failure to open file` | az `ORACLE_WALLET_DIR` nem tartalmazza a wallet fájljait |
| `DPY-6005: cannot connect to database` | hibás belépési adatok vagy wallet-jelszó |
| `ORA-20987: APEX - Application not found` | hibás alkalmazásazonosító vagy `APEX_WORKSPACE_ID` |
| `404 Not Found` a `/` útvonalon HTTP-n | a végpont a `/mcp` (vagy a `--path` értéke) |

## Licenc

MIT, lásd: [LICENSE](LICENSE). Copyright © 2026 TechFernandes.

## Szerzők

- Eredeti projekt: TechFernandes ([TechFernandesLTDA/apex-mcp](https://github.com/TechFernandesLTDA/apex-mcp)).
- A fork módosításai (opcionális wallet, kapcsolatellenőrzés, biztonsági audit): Bozsik Armand Viktor.
