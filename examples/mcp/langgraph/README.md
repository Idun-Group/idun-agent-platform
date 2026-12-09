# MCP servers (LangGraph)

A minimal LangGraph chatbot that gains its tools from three remote MCP servers declared in `config.yaml`. The agent code itself contains zero tool definitions: every tool comes from the MCP registry the engine builds at boot.

MCP servers used here:

- **`docs-idun`** at `https://gitmcp.io/Idun-Group/idun-agent-platform` — Idun documentation MCP, lets the agent search the Idun docs from inside the conversation.
- **`data-gouv`** at `https://mcp.data.gouv.fr/mcp` — the French government open-data MCP, exposes search and metadata tools over `data.gouv.fr` datasets.
- **`floo`** at `https://api.getfloo.com/mcp` — Floo, a platform that runs agents' web apps in production (hosting, Postgres, auth, scheduled jobs and storage). Its tools let the agent list and create apps, deploy, read logs and set env vars. It needs a Floo API key: replace `your-floo-api-key` in the `floo` entry's `Authorization` header in `config.yaml` with your key before starting the engine (the config loader reads the header literally, it does not expand env vars). Floo also supports OAuth. Docs: https://getfloo.com/docs/guides/mcp

All three use the `streamable_http` transport, which is the default.

## Run

```bash
cp .env.example .env
# fill GEMINI_API_KEY (https://aistudio.google.com/apikey)
# replace your-floo-api-key in config.yaml with your Floo API key
pip install idun-agent-engine langgraph langchain-google-genai
idun init
```

Browser opens at `http://localhost:8000`. Try prompts like:

- *"Search the Idun docs for `managed prompts`."*
- *"Find datasets about French unemployment statistics."*
- *"List my Floo apps and show the latest deploy status."*

## What to look for

- Boot log: `🔧 MCP Server docs-idun: [streamable_http]`, `🔧 MCP Server data-gouv: [streamable_http]` and `🔧 MCP Server floo: [streamable_http]`.
- `http://localhost:8000/admin/mcp/` lists all three servers. Click the wrench icon next to any of them to probe and list the tools it advertises.
- The agent picks tools from ANY server depending on the question, with no per-server routing code on your side. No agent code changes were needed for Floo: `get_langchain_tools_sync()` picks up every server declared in `config.yaml`.

## How it works

`get_langchain_tools_sync()` reads the engine's in-memory MCP registry (set by `server/lifespan.py` after `config.yaml` is parsed) and returns a flat list of LangChain `BaseTool` instances. `ChatGoogleGenerativeAI.bind_tools(tools)` binds them all to Gemini for tool calling. The `ToolNode` + `tools_condition` pattern routes Gemini's tool-call requests through ADK-style execution and feeds results back into the chat loop.

Source: [`libs/idun_agent_engine/src/idun_agent_engine/mcp/helpers.py`](https://github.com/Idun-Group/idun-agent-platform/blob/main/libs/idun_agent_engine/src/idun_agent_engine/mcp/helpers.py).
