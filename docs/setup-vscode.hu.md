[English](setup-vscode.md) · **Magyar**

# apex-mcp — Telepítés VS Code-hoz / GitHub Copilothoz

> A VS Code 2025 júliusában kapott (általánosan elérhető) MCP-támogatást a GitHub Copilot bővítményen keresztül.
> Az apex-mcp **Copilot Agent Mode**-ban mind a 86 eszközzel működik.

---

## Előfeltételek

- VS Code 1.93+
- GitHub Copilot bővítmény, bekapcsolt Copilot Chattel
- Bekapcsolt Copilot Agent Mode (Settings → Copilot → Agent Mode)

---

## Konfiguráció

### Fontos: a VS Code eltérő formátumot használ

A VS Code `.vscode/mcp.json` fájlja a `"servers"` kulcsot használja (nem az `"mcpServers"`-t), és
`"type"` mezőt követel meg. Ez **eltér** a Claude, a Cursor és a Gemini formátumától.

A repóban lévő `.vscode/mcp.json` a helyes formátumot használja:

```json
{
  "servers": {
    "apex-mcp": {
      "type": "stdio",
      "command": "python",
      "args": ["-m", "apex_mcp"],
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
    }
  }
}
```

> HTTP módhoz a VS Code a `"type": "http"` beállítást is elfogadja egy `"url"` mezővel.

### Beállítási lépések

1. Írja be a belépési adatokat a repó `.vscode/mcp.json` fájljába
2. Nyissa meg a VS Code-ot az apex-mcp könyvtárában
3. A VS Code felajánlja az MCP-szerver engedélyezését — kattintson az **Enable** gombra
4. Nyissa meg a Copilot Chatet (Ctrl+Alt+I), és váltson **Agent** módra

---

## Az apex-mcp használata Copilot Agent Mode-ban

A Copilot Chatben, kiválasztott Agent móddal:

```
@apex-mcp Connect to Oracle and show me all APEX applications
```

Vagy `@` említés nélkül (a Copilot automatikusan az elérhető MCP-eszközökhöz irányítja a kérést):

```
List all tables in the Oracle schema and generate CRUD pages for EMPLOYEES
```

### Példa többlépéses munkafolyamatra

```
1. Connect to Oracle database
2. List all APEX apps in workspace TEA
3. Get details for app 100
4. Add a new page 25 with an Interactive Report on the ORDERS table
5. Verify the page was created
```

---

## Codespaces / távoli fejlesztés

Távoli VS Code vagy GitHub Codespaces esetén HTTP transzportot kell használni:

### A Codespace termináljában:

```bash
ORACLE_DB_USER=YOUR_SCHEMA \
ORACLE_DB_PASS=YOUR_PASSWORD \
ORACLE_DSN=YOUR_DSN \
ORACLE_WALLET_DIR=/path/to/wallet \
ORACLE_WALLET_PASSWORD=YOUR_WALLET_PW \
APEX_WORKSPACE_ID=YOUR_WORKSPACE_ID \
APEX_SCHEMA=YOUR_SCHEMA \
APEX_WORKSPACE_NAME=YOUR_WORKSPACE \
apex-mcp --transport streamable-http --host 0.0.0.0 --port 8000
```

### A `.vscode/mcp.json` fájlban:

```json
{
  "servers": {
    "apex-mcp": {
      "type": "http",
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

---

## Hibaelhárítás

| Probléma | Megoldás |
|---------|----------|
| Agent módban nem jelennek meg eszközök | Nézze meg a hibákat a VS Code Output → MCP nézetében |
| `"servers" not recognized` | Legyen VS Code 1.93+, és a Copilot bővítmény legyen frissítve |
| `"type" is required` | A VS Code elutasítja a `"type": "stdio"` vagy `"type": "http"` nélküli konfigurációt |
| Az eszközök látszanak, de hibára futnak | Ellenőrizze a környezeti változókat — az Oracle wallet útvonala abszolút legyen |
| Helyben működik, távoli környezetben nem | Távoli kapcsolatokhoz HTTP transzportot kell használni (lásd fent) |

---

## Formátumok összehasonlítása

| Kliens | Legfelső szintű kulcs | Type mező |
|--------|--------------|-----------|
| VS Code | `"servers"` | Kötelező (`"stdio"` vagy `"http"`) |
| Claude Code | `"mcpServers"` | Nem használt |
| Cursor | `"mcpServers"` | Nem használt |
| Gemini | `"mcpServers"` | Nem használt |

---

*pt-BR: Para configuração em português, veja o README principal.*
