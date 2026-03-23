# Web AI Tools

WebCanvas ships with built-in support for AI-assisted development. Two complementary pieces cover different use cases.

---

## SKILL: thorvg-webcanvas

`SKILL.md` is a structured prompt guide for AI coding agents (Claude Code, Cursor, Copilot, etc.). It tells the agent:

- When to reach for `@thorvg/webcanvas` vs. other rendering approaches
- Which renderer to pick (`gl` / `wg` / `sw`) and why
- Critical patterns to follow — initialization, animation callbacks, memory cleanup
- Common tasks with copy-paste code snippets

Place `SKILL.md` in your project root (or point your AI tool at it) so the agent has full context when writing WebCanvas code.

**File:** [`packages/webcanvas/skills`](https://github.com/thorvg/thorvg.web/skills)

---

## Machine-Readable API Docs

`llms.txt` and `llms-full.txt` follow the [llms.txt standard](https://llmstxt.org) — a convention for exposing library documentation in a format AI tools can reliably consume.

- **`llms.txt`** — a structured index of all APIs, classes, and methods with one-line descriptions
- **`llms-full.txt`** — the complete API reference in plain markdown, including parameters, return types, and examples

Both files are auto-generated from TypeDoc on every build and included in the npm package. AI tools and MCP servers can fetch them directly to answer questions about the API without hallucinating method signatures.

**URLs:**
- https://thorvg.github.io/thorvg.web/llms.txt
- https://thorvg.github.io/thorvg.web/llms-full.txt
