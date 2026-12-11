[English](setup-gemini.md) · **Magyar**

# apex-mcp — Telepítés Google Geminihez

> A Gemini CLI és a Google ADK egyaránt támogatja az MCP-szervereket.
> Az apex-mcp **stdio**-n (Gemini CLI) vagy **HTTP**-n (Google ADK) keresztül működik.

---

## A lehetőség: Gemini CLI

### 1. A Gemini CLI telepítése

```bash
npm install -g @google/gemini-cli
# or: pip install gemini-cli
```

### 2. Az apex-mcp konfigurálása

A Gemini CLI az MCP-konfigurációt a projekt gyökerében lévő `.gemini/settings.json` fájlból olvassa
(ez a repóban már megtalálható `.gemini/settings.json` néven).

Globális konfigurációhoz hozza létre vagy szerkessze a `~/.gemini/settings.json` fájlt:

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

### 3. Ellenőrzés

```bash
gemini
# In the chat:
> /mcp list
# Should show apex-mcp with 86 tools
```

### 4. FastMCP-gyorsmegoldás

Ha a `fastmcp` telepítve van:

```bash
fastmcp install gemini-cli /path/to/apex-mcp/apex_mcp/server.py
```

Ez automatikusan beállítja a Gemini CLI-t az apex-mcp használatára.

---

## B lehetőség: Gemini CLI HTTP-n keresztül (távoli szerver)

Ha az apex-mcp távoli gépen vagy konténerben fut:

```json
{
  "mcpServers": {
    "apex-mcp": {
      "httpUrl": "http://your-server:8000/mcp"
    }
  }
}
```

A szerver indítása:

```bash
apex-mcp --transport streamable-http --host 0.0.0.0 --port 8000
```

> **Biztonság:** a `0.0.0.0` címhez kötés minden hálózati interfészen elérhetővé teszi a szervert.
> Éles használathoz hitelesítő reverse proxyt kell elé tenni.

---

## C lehetőség: Google ADK (Python)

```python
import asyncio
from google.adk.agents import Agent
from google.adk.tools.mcp_tool.mcp_toolset import MCPToolset, StdioServerParameters

async def main():
    toolset = MCPToolset(
        connection_params=StdioServerParameters(
            command="python",
            args=["-m", "apex_mcp"],
            env={
                "ORACLE_DB_USER": "YOUR_SCHEMA",
                "ORACLE_DB_PASS": "YOUR_PASSWORD",
                "ORACLE_DSN": "YOUR_DSN",
                "ORACLE_WALLET_DIR": "/path/to/wallet",
                "ORACLE_WALLET_PASSWORD": "YOUR_WALLET_PW",
                "APEX_WORKSPACE_ID": "YOUR_WORKSPACE_ID",
                "APEX_SCHEMA": "YOUR_SCHEMA",
                "APEX_WORKSPACE_NAME": "YOUR_WORKSPACE",
            }
        )
    )

    agent = Agent(
        model="gemini-2.0-flash",
        name="apex_developer",
        instruction="Build Oracle APEX applications using the available tools.",
        tools=[toolset],
    )

    # The toolset lifecycle is managed by the agent runner
    async with toolset:
        result = await agent.run("Connect to Oracle and list all APEX apps.")
        print(result)

asyncio.run(main())
```

---

## Hibaelhárítás

| Probléma | Megoldás |
|---------|----------|
| `MCP server not found` | Ellenőrizze, hogy a `cwd` az `apex_mcp/` mappát tartalmazó könyvtárra mutat-e |
| Az eszközök nem jelennek meg | Ellenőrizze, hogy a Python szerepel-e a PATH-ban; próbálja ki: `python --version` |
| `ModuleNotFoundError` | Futtassa a `pip install -e .` parancsot az apex-mcp könyvtárából |
| HTTP-kapcsolat elutasítva | Indítsa a szervert így: `apex-mcp --transport streamable-http` |

---

*pt-BR: Para configuração em português, veja o README principal.*
