[English](setup-cursor.md) · **Magyar**

# apex-mcp — Telepítés Cursor IDE-hez

> A Cursor a 0.43-as verzió óta natívan támogatja az MCP-t.
> Az apex-mcp a Cursorban elérhető bármely modellel működik (Claude, GPT-4o stb.).

---

## Gyors beállítás

### 1. Az MCP-beállítások megnyitása

A Cursorban: `Cursor Settings` → `MCP` → `Add new global MCP server`

Vagy közvetlenül a `.cursor/mcp.json` szerkesztésével (ez a repóban már megtalálható).

### 2. Az apex-mcp konfigurálása

A repóban lévő `.cursor/mcp.json` helyőrzőkkel előre ki van töltve:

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
    }
  }
}
```

Az összes `YOUR_*` helyőrzőt a tényleges értékekre kell cserélni.

### 3. Ellenőrzés

A Cursor csevegőpaneljén keresse az MCP-eszközök jelzőjét. A következőt is beírhatja:

```
List all available APEX tools
```

A Cursor megmutatja, mely MCP-eszközöket találta.

---

## Globális és projektszintű konfiguráció

| Hatókör | Hely | Mikor használandó |
|-------|----------|----------|
| Projekt | `.cursor/mcp.json` (ez a fájl) | Ezen a konkrét projekten végzett munkához |
| Globális | `~/.cursor/mcp.json` | Ha az apex-mcp több projektben is használatos |

Globális konfigurációhoz ugyanez a formátum érvényes, de a `cwd` abszolút útvonal legyen.

---

## Az apex-mcp használata különböző modellekkel

Az apex-mcp a Cursor bármely modelljével működik — az eszközök modellfüggetlenek.
A nagyobb kontextusú modellek (Claude 3.5 Sonnet, GPT-4o) azonban az eszközhívások
nagy száma miatt jobban kezelik az összetett, többlépéses APEX-építéseket.

### Javasolt munkafolyamat a Cursorban

1. Nyissa meg a Chat panelt (⌘L / Ctrl+L)
2. Válassza az **Agent** módot (ne az Ask vagy Edit módot)
3. Kezdje ezzel: `Connect to Oracle and show me the current APEX apps`
4. Építkezzen lépésenként: `Add a CRUD page for the PRODUCTS table`

---

## Hibaelhárítás

| Probléma | Megoldás |
|---------|----------|
| A szerver „error” állapotot mutat | Nézze meg a Cursor MCP-naplóit: `View → Output → MCP` |
| `python: not found` | Adja meg a teljes útvonalat: `"command": "/usr/bin/python3"` vagy a venv útvonalát |
| Az eszközök megjelennek, de hibára futnak | Ellenőrizze a környezeti változókat — az Oracle belépési adatainak helyesnek kell lenniük |
| Claude-dal működik, GPT-vel nem | Egyes modellek eltérően kezelik az eszközsémákat; próbálja másképp megfogalmazni a kérést |

---

*pt-BR: Para configuração em português, veja o README principal.*
