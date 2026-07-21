# caw-feedback

Public feedback intake for **CAW** — a place to report bugs and request features.

## About CAW

CAW provides independently useful capabilities that combine to provide powerful context and agentic workflows enabling your agents to build software sustainably. All capabilities are dual-channel: a React-based web application for humans and rich MCP tooling for agents. **Everything you can do, agents can do too.**

Capabilities:

- **Content Management** — build your agent knowledge base in lock-step with your code base
- **Templates** — Handlebars-powered document, prompt and saved-search templates
- **Agent Orchestration** — browser-based reskinning and multi-level, cross-vendor orchestration of Claude Code, Codex and Cursor
- **Stories** — thin-slice story lifecycle with per-stage templates and prompts
- **Search** — metadata, full-text, RAG (semantic) and ancestor-walk search across all entities

### Install

```bash
npm install -g @kelceyp/caw
caw start
```

Then open <http://localhost:2229>. Requires **Node.js v24+**.

Full documentation, screenshots, commands and optional integrations (Caddy, PM2, Docker, Git, GitHub CLI): <https://www.npmjs.com/package/@kelceyp/caw>

---

## Filing feedback

The CAW source code lives in a private repository. This repo exists so anyone using CAW can file a bug report or suggest a feature without needing access to the source.

Open **[a new issue](https://github.com/kelceyp-mcp-servers/caw-feedback/issues/new/choose)** and pick a template:

- **Bug report** — something isn't working as expected.
- **Feature request** — something is missing that you'd like to see.

Please avoid pasting secrets, tokens, or file paths that include your username or machine name. Issues here are public.

### Reporting security issues

**Do not open a public issue for a security problem.** See [SECURITY.md](SECURITY.md) for how to report vulnerabilities privately.

### What this repo is not

- It does not contain CAW source code.
- It does not accept pull requests — fixes land in the private source repo.
- It is not a support channel — for questions, please use the issue templates and be patient.
