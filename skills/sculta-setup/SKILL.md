---
name: sculta-setup
description: Use when installing or connecting Sculta (sculta-mcp / sculta CLI) to an agent, configuring its MCP server, or setting up constrained decoding with the Sculta-Pipe GBNF grammar for local inference engines.
---

# Setting up Sculta

## Build
```bash
cargo build --release   # native binaries: sculta, sculta-mcp
```

## MCP config (Claude Code, Cursor, Codex, Antigravity, ...)
Zero-install via the npm package `sculta-3d`, or point `command` at the compiled `sculta-mcp` binary:
```json
{
  "mcpServers": {
    "sculta": {
      "command": "npx",
      "args": ["-y", "-p", "sculta-3d", "sculta-mcp", "--root", "/path/to/project"]
    }
  }
}
```
Optional session journaling: `--log <path>` or env `SCULTA_MCP_LOG` (JSONL).
The server is stateful stdio JSON-RPC 2.0 with 4 tools (~1,300 o200k tokens), native/WASM parity, and zero-token lint when output is clean.

## Shell-only agents
No MCP needed: pipe scripts into `sculta eval`. Read the spec first with `sculta spec` (~820 tokens), then `sculta spec --topic deform|curves|uv|remesh|scene|patterns`.

## Constrained decoding (llama.cpp, vLLM, XGrammar)
```bash
sculta spec --gbnf > sculta_pipe.gbnf   # or use grammar/sculta_pipe.gbnf in the repo
```
This gives zero-syntax-error generation.

## Further docs
`docs/agent-setup.md` (interactive setup runbook) and `skills/sculta/SKILL.md` in the Sculta repo. Use the `sculta` skill for the modeling workflow.
