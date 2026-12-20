# Syntrace-mcp
A Model Context Protocol server that lets AI coding agents (Claude Code, Cursor, editors) query Syntrace directly.


## 1. Purpose
 
Developers already work inside agents and editors. This repo exposes Syntrace as **tools** the agent can call, so it can answer "where is X?" and "what calls Y?" from a real index instead of grepping blindly.
 
Two modes:
- **Local mode:** imports the `syntrace` pipeline and reads a local index (zero setup, private).
- **Remote mode:** talks to `syntrace-api` over HTTP with an API key (shared team index).
 
**Ships as:** a package runnable with one command (`uvx syntrace-mcp` or `npx`), plus copy-paste config snippets for popular clients.
 
## 2. Architecture
 
```mermaid
flowchart LR
    AG[Agent / editor<br/>Claude Code, Cursor] -->|MCP: stdio or HTTP| S[syntrace-mcp server]
    subgraph syntrace-mcp
        S --> T[Tools]
        S --> R[Resources]
        S --> PR[Prompts]
        T --> B{Backend adapter}
    end
    B -->|local| PL[syntrace library<br/>local index]
    B -->|remote| API[syntrace-api]
```
 
The backend adapter is a small interface (`search`, `ask`, `symbol`, `neighbors`, `path`, `impact`) with two implementations, so tools never care where data comes from.
 
## 3. Tool map (target)
 
| Tool | Input | Returns | Phase |
|---|---|---|---|
| `search_code` | query, k, filters | ranked chunks with path and lines | M1 |
| `get_symbol` | symbol or path:line | signature, docstring, source, location | M2 |
| `find_callers` | symbol, depth | who calls it | M2 |
| `find_callees` | symbol, depth | what it calls | M2 |
| `trace_path` | symbol A, symbol B | connection path between them | M2 |
| `impact_of_change` | symbol | reverse dependencies | M2 |
| `ask_repo` | question | cited answer | M2 |
| `index_repo` | path | job status | M4 |
 
Resources (read-only context): repo file tree, module summaries. Prompts: ready-made templates like "explain this module" or "plan a change to X".
 
## 4. How an agent uses it
 
```mermaid
sequenceDiagram
    actor Dev
    participant Agent as Claude Code
    participant MCP as syntrace-mcp
    participant Core as Syntrace engine
 
    Dev->>Agent: "Add rate limiting to login"
    Agent->>MCP: search_code("login handler")
    MCP->>Core: search
    Core-->>MCP: auth/views.py:LoginView
    MCP-->>Agent: results + line ranges
    Agent->>MCP: find_callers("LoginView.post")
    MCP-->>Agent: urls.py, tests
    Agent->>MCP: impact_of_change("check_credentials")
    MCP-->>Agent: dependent symbols
    Agent-->>Dev: grounded plan with real file references
```
 
## 5. Phases
 
### M1: Local server with one tool → ships in R2
- Use the official MCP SDK; stdio transport.
- Single tool: `search_code`, backed by the local pipeline.
- Config: index location via env var or CLI flag.
- Docs: how to add it to Claude Code and one other client.
 
**Done when:** from Claude Code you can ask it to search a repo and it returns cited results.
 
### M2: Structure and Q&A tools → ships in R3
- Add `get_symbol`, `find_callers`, `find_callees`, `trace_path`, `impact_of_change`, `ask_repo`.
- Write tool descriptions carefully: agents choose tools by their descriptions, so state when to use each and what the output means.
- Keep outputs compact (path, lines, short snippet) to save the agent's context window.
 
**Done when:** an agent can answer a "how does A connect to B" task using only these tools.
 
### M3: Resources and prompts → ships in R4
- Resources: repo tree, per-module summaries.
- Prompts: "explain module", "trace a feature", "plan a change".
- Output-size controls (limit and truncation notes).
 
### M4: Remote mode → ships in R5
- Backend adapter for `syntrace-api` with API key auth.
- HTTP transport for hosted use.
- `index_repo` and job status tool.
- Clear errors when the repo isn't indexed yet.
 
### M5: Packaging and docs → ships in R5
- One-command install (`uvx` or `npx`), versioned releases.
- Config snippets for Claude Code, Cursor, and other MCP clients.
- Troubleshooting guide, demo recording.
- Tests with an MCP client harness (call every tool against a fixture index).
 
## 6. Tech choices
 
| Concern | Choice |
|---|---|
| Language | Python (shares the library directly in local mode) |
| SDK | Official MCP Python SDK |
| Transports | stdio first, HTTP later |
| Tests | pytest + MCP client harness |
 
## 7. Risks
 
| Risk | Mitigation |
|---|---|
| Tool output floods the agent's context | Compact outputs, `limit` params, truncation messages |
| Agent picks the wrong tool | Precise descriptions, few well-separated tools |
| Stale index returns wrong lines | Include indexed commit in results; warn when behind |
| Exposing private code remotely | API-key auth, per-repo access, local mode as the default |
 
