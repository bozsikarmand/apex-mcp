[English](setup-zai.md) · **Magyar**

# apex-mcp — Telepítés ZAI-jal (Z.AI Vision)

> A ZAI vizuális MI-eszköz, amely kiegészíti az apex-mcp-t.
> Az apex-mcp **építi** az Oracle APEX alkalmazásokat; a ZAI **látja és ellenőrzi** őket.
> Együtt működnek — nem egymás alternatívái.

---

## Szerepmegosztás

| Képesség | apex-mcp | ZAI |
|------------|----------|-----|
| APEX-oldalak létrehozása | ✅ | ❌ |
| Régiók, elemek, gombok hozzáadása | ✅ | ❌ |
| SQL-lekérdezések futtatása | ✅ | ❌ |
| REST-végpontok generálása | ✅ | ❌ |
| A renderelt UI képernyőképeinek megtekintése | ❌ | ✅ |
| Az elrendezés helyességének ellenőrzése | ❌ | ✅ |
| Renderelési hibák diagnosztizálása | ❌ | ✅ |
| Szöveg kinyerése képernyőképekből | ❌ | ✅ |
| Adatvizualizációk elemzése | ❌ | ✅ |

---

## A két szerver együttes futtatása

A két MCP-szerver egyszerre futhat a Claude Code-ban (vagy bármely MCP-kompatibilis kliensben).

### `.mcp.json` mindkét szerverrel

```json
{
  "mcpServers": {
    "apex-mcp": {
      "command": "python",
      "args": ["-m", "apex_mcp"],
      "cwd": "/path/to/apex-mcp",
      "env": {
        "ORACLE_DB_USER": "YOUR_SCHEMA",
        "ORACLE_DB_PASS": "YOUR_PASSWORD",
        "ORACLE_DSN": "YOUR_DSN",
        "ORACLE_WALLET_DIR": "/path/to/wallet",
        "ORACLE_WALLET_PASSWORD": "YOUR_WALLET_PW",
        "APEX_WORKSPACE_ID": "YOUR_WORKSPACE_ID",
        "APEX_SCHEMA": "YOUR_SCHEMA",
        "APEX_WORKSPACE_NAME": "YOUR_WORKSPACE"
      }
    },
    "zai": {
      "command": "npx",
      "args": ["-y", "zai-mcp-server"]
    }
  }
}
```

---

## Javasolt munkafolyamatok

### 1. munkafolyamat: építés és ellenőrzés

```
1. [apex-mcp] apex_connect — connect to Oracle
2. [apex-mcp] apex_create_app(app_id=300, app_name="HR Portal") — create app
3. [apex-mcp] apex_generate_crud(table_name="EMPLOYEES") — generate pages
4. [apex-mcp] apex_finalize_app() — finalize
5. [ZAI] Take screenshot of the rendered app in APEX browser
6. [ZAI] analyze_image — verify layout, check for rendering issues
```

### 2. munkafolyamat: vizuális hibák felderítése

```
1. [ZAI] diagnose_error_screenshot(screenshot) — identify the error
2. [apex-mcp] apex_get_page_details(page_id=...) — inspect page config
3. [apex-mcp] apex_update_region(...) — fix the issue
4. [ZAI] analyze_image — confirm fix looks correct
```

### 3. munkafolyamat: adatok kinyerése képernyőképekből

```
1. [ZAI] extract_text_from_screenshot — get values from a chart or table
2. [apex-mcp] apex_run_sql — validate data against database
3. [ZAI] analyze_data_visualization — deeper chart analysis
```

---

## Eszköznév-ütközések

Az apex-mcp és a ZAI eszközneve eltér egymástól — ütközés nincs.

| Szerver | Eszköznév-minta | Példa |
|--------|---------------------|---------|
| apex-mcp | `apex_*` | `apex_add_page`, `apex_run_sql` |
| ZAI | leíró nevek | `analyze_image`, `ui_diff_check` |

A Claude és más MI-kliensek az eszköznevek alapján automatikusan a megfelelő
szerverhez irányítják a hívásokat.

---

## A ZAI telepítése

A ZAI MCP-szerverként npm-en keresztül érhető el:

```bash
npx -y zai-mcp-server
```

Vagy tartós telepítéshez:

```bash
npm install -g zai-mcp-server
```

A legfrissebb telepítési útmutató a [ZAI dokumentációjában](https://zai.ai/docs) található.

---

*pt-BR: Para configuração em português, veja o README principal.*
