[English](setup-claude.md) · **Magyar**

# apex-mcp — Telepítés Claude-hoz (Code és Desktop)

> A Claude Code és a Claude Desktop natívan, stdio-n keresztül támogatja az MCP-t.
> Az apex-mcp elsődlegesen tesztelt konfigurációja ez.

---

## Claude Code (CLI)

### 1. Az apex-mcp telepítése

```bash
cd /path/to/apex-mcp
pip install -e .
```

### 2. `.mcp.json` létrehozása a projekt gyökerében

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

> A Claude Code automatikusan beolvassa a megnyitott mappa gyökerében lévő
> `.mcp.json` fájlt. További konfiguráció nem szükséges.

### 3. Ellenőrzés

Nyissa meg a Claude Code-ot a projekt könyvtárában, és futtassa:

```
/mcp
```

Az `apex-mcp`-nek `connected` állapotban, 86 elérhető eszközzel kell megjelennie.

### 4. Első használat

```
Connect to the Oracle database and show me the available APEX applications.
```

A Claude automatikusan meghívja az `apex_connect` → `apex_list_apps` eszközöket.

---

## Claude Desktop

### 1. A konfigurációs fájl helye

| Operációs rendszer | Útvonal |
|----|------|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

### 2. Az apex-mcp felvétele a konfigurációba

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

### 3. A Claude Desktop újraindítása

Az MCP-szerver a Claude Desktoppal együtt indul. A csevegőfelületen a kalapács
ikon (🔨) jelzi az elérhető eszközöket.

---

## Hibaelhárítás

| Probléma | Megoldás |
|---------|----------|
| A `/mcp` nem mutat szervert | Ellenőrizze, hogy a `.mcp.json` abban a munkakönyvtárban van-e, ahonnan a Claude Code-ot indította |
| `ModuleNotFoundError: apex_mcp` | Futtassa a `pip install -e .` parancsot az `mcp-server/` könyvtárból |
| `ORA-12541: no listener` | Ellenőrizze az `ORACLE_DSN` értékét és a wallet útvonalát; az mTLS-hez szükségesek a wallet fájljai |
| `ORA-28759: failure to open file` | Az `ORACLE_WALLET_DIR` a `cwallet.sso` fájlt tartalmazó könyvtárra mutasson |
| Az eszközhívások időtúllépéssel leállnak | Az adatbázis tétlen; a kapcsolat felélesztéséhez először hívja meg az `apex_connect` eszközt |
| A szerver munkamenet közben bontja a kapcsolatot | Hosszabb tétlenség után ez szokásos; az apex-mcp a következő eszközhíváskor automatikusan újracsatlakozik |

---

## Környezeti változók

| Változó | Leírás | Példa |
|----------|-------------|---------|
| `ORACLE_DB_USER` | Oracle-séma neve | `TEA_APP` |
| `ORACLE_DB_PASS` | Az Oracle-séma jelszava | `MyPass@2024` |
| `ORACLE_DSN` | TNS-alias vagy kapcsolódási sztring | `mydb_tp` |
| `ORACLE_WALLET_DIR` | A wallet fájljait tartalmazó könyvtár | `/opt/wallet` |
| `ORACLE_WALLET_PASSWORD` | Wallet-jelszó | `walletpw` |
| `APEX_WORKSPACE_ID` | Az APEX-munkaterület numerikus azonosítója | `8822816515098715` |
| `APEX_SCHEMA` | Az APEX-objektumokat birtokló séma | `TEA_APP` |
| `APEX_WORKSPACE_NAME` | Az APEX-munkaterület neve | `TEA` |

---

## SQLcl MCP kiegészítő szerver (opcionális)

Az [SQLcl MCP](https://www.oracle.com/database/sqldeveloper/technologies/sqlcl/) opcionális kiegészítő szerver, amely közvetlen SQL-hozzáférést ad az Oracle-adatbázishoz. Ha az apex-mcp mellett be van állítva, az MI-ágens az apex-mcp APEX-specifikus eszközein túl tetszőleges SQL-, PL/SQL- és SQLcl-parancsokat is futtathat.

### Követelmények

- **SQLcl 25.2 vagy újabb**, a `-mcp` kapcsoló támogatásával.

### 1. Kapcsolat mentése az SQLcl-ben

Az SQLcl MCP használata előtt mentsen el egy névvel ellátott kapcsolatot, hogy a szerver jelszóbekérés nélkül hitelesíthessen:

```bash
sql /nolog
```

Ezután az SQLcl-ben:

```sql
conn -save myconn -savepwd user/pass@dsn
```

Ez biztonságosan eltárolja a kapcsolatot az SQLcl kapcsolattárában.

### 2. Az SQLcl felvétele a `.mcp.json` fájlba

Vegye fel az `sqlcl` bejegyzést a meglévő `apex-mcp` bejegyzés mellé:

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
    "sqlcl": {
      "command": "/path/to/sqlcl/bin/sql",
      "args": ["-mcp"],
      "env": {}
    }
  }
}
```

### 3. Mindkét szerver ellenőrzése

Nyissa meg a Claude Code-ot, és futtassa:

```
/mcp
```

Az `apex-mcp`-nek és az `sqlcl`-nek is `connected` állapotban kell megjelennie.

### Az SQLcl MCP hozzáadásának előnyei

- **Auditnaplózás** -- Az SQLcl MCP-n keresztül futtatott minden SQL a `DBTOOLS$MCP_LOG` táblába kerül, így az MI által generált lekérdezések teljes auditnyoma megmarad.
- **Munkamenet-követés** -- Az SQLcl MCP munkamenetei látszanak a `V$SESSION` nézetben, így az aktív kapcsolatok a DBA-eszközökből könnyen figyelhetők és kezelhetők.
- **Közvetlen SQL-hozzáférés** -- Ad hoc lekérdezések, DDL és PL/SQL-blokkok futtathatók, amelyek túlmutatnak a strukturált APEX-eszközökön.
- **Az apex-mcp kiegészítése** -- Az apex-mcp az APEX-alkalmazások építésére, az SQLcl MCP az adatok feltárására, a sémakezelésre és a hibakeresésre való.

---

*pt-BR: Para configuração em português, veja o README principal.*
