[English](setup-gpt.md) · **Magyar**

# apex-mcp — Telepítés GPT-hez / OpenAI-hoz

> Az OpenAI eszközei **Streamable HTTP** transzporton keresztül támogatják az MCP-t.
> Csatlakozás előtt az apex-mcp-t HTTP-szerverként kell elindítani.

---

## A lehetőség: OpenAI Agents SDK (Python)

Automatizált munkafolyamatokhoz ez a javasolt integrációs mód.

### 1. Az apex-mcp indítása HTTP módban

```bash
cd /path/to/apex-mcp
export ORACLE_DB_USER=YOUR_SCHEMA
export ORACLE_DB_PASS=YOUR_PASSWORD
export ORACLE_DSN=YOUR_DSN
export ORACLE_WALLET_DIR=/path/to/wallet
export ORACLE_WALLET_PASSWORD=YOUR_WALLET_PW
export APEX_WORKSPACE_ID=YOUR_WORKSPACE_ID
export APEX_SCHEMA=YOUR_SCHEMA
export APEX_WORKSPACE_NAME=YOUR_WORKSPACE

apex-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

A szerver a `http://127.0.0.1:8000/mcp` címen indul el.

### 2. Az OpenAI Agents SDK telepítése

```bash
pip install openai-agents
```

### 3. Csatlakozás Pythonból

```python
import asyncio
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp

async def main():
    # Connect to the running apex-mcp server
    async with MCPServerStreamableHttp(url="http://127.0.0.1:8000/mcp") as apex:
        agent = Agent(
            name="APEX Developer",
            instructions=(
                "You are an Oracle APEX developer. Use the apex-mcp tools "
                "to build and modify APEX applications. Always call apex_connect "
                "before any database operation."
            ),
            mcp_servers=[apex],
        )
        result = await Runner.run(
            agent,
            "Connect to the database and list all APEX applications."
        )
        print(result.final_output)

asyncio.run(main())
```

### 4. Többkörös példa

```python
async def build_crud_app():
    async with MCPServerStreamableHttp(url="http://127.0.0.1:8000/mcp") as apex:
        agent = Agent(
            name="APEX Builder",
            instructions="Build Oracle APEX applications using apex-mcp tools.",
            mcp_servers=[apex],
        )
        runner = Runner()

        # Step 1: connect
        await runner.run(agent, "Connect to Oracle and verify connection status.")

        # Step 2: create app
        await runner.run(agent, "Create a new APEX app with ID 300, name 'HR Portal'.")

        # Step 3: generate CRUD
        await runner.run(agent, "Generate a CRUD page for the EMPLOYEES table.")

        # Step 4: finalize
        result = await runner.run(agent, "Finalize the application.")
        print(result.final_output)

asyncio.run(build_crud_app())
```

---

## B lehetőség: ChatGPT Desktop

A ChatGPT Desktop (macOS/Windows) 2024 vége óta támogatja az MCP-t. A konfiguráció
formátuma a Claude Desktopéhoz hasonló.

> **Megjegyzés:** a ChatGPT Desktop MCP-támogatása folyamatosan változik. Az aktuális állapotot az
> [OpenAI dokumentációjában](https://platform.openai.com/docs) érdemes ellenőrizni.

### A konfiguráció helye

| Operációs rendszer | Útvonal |
|----|------|
| macOS | `~/Library/Application Support/ChatGPT/mcp_config.json` |
| Windows | `%APPDATA%\ChatGPT\mcp_config.json` |

### Konfigurációs formátum (stdio)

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

---

## C lehetőség: GitHub Copilot

A GitHub Copilot a VS Code MCP-integrációját használja. Lásd: [setup-vscode.hu.md](setup-vscode.hu.md).

---

## Ismert korlátok OpenAI esetén

| Korlát | Részletek |
|------------|---------|
| HTTP szükséges | Az OpenAI Agents SDK nem támogatja a stdio-t; a `--transport streamable-http` kapcsolót kell használni |
| Egy felhasználó | Az apex-mcp munkamenet-singletonja miatt egyszerre csak egy aktív importmunkamenet lehet |
| Nincs streamelt eszközkimenet | Az eredmények teljes JSON-ként érkeznek; a nagy kimenetek csonkolódhatnak |
| Hitelesítés | Az apex-mcp HTTP-szervere nem rendelkezik hitelesítési réteggel — `127.0.0.1`-hez kell kötni (alapértelmezett) |

---

## Hibaelhárítás

| Probléma | Megoldás |
|---------|----------|
| `ConnectionRefusedError` | Először indítsa el: `apex-mcp --transport streamable-http` |
| `404 Not Found` | Az alapértelmezett útvonal a `/mcp`; ellenőrzés: `curl http://127.0.0.1:8000/mcp` |
| Üres az eszközlista | Valószínűleg meghiúsult a HTTP-kézfogás; nézze meg a szerver naplóit |
| `ORA-` hibák az eszköz válaszában | Ezek Oracle-adatbázishibák — ellenőrizze a belépési adatokat és a walletet |

---

*pt-BR: Para configuração em português, veja o README principal.*
