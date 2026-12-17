<p align="center"><img src="assets/hero.svg" width="100%" alt="AI Engineer — agent harnesses, evals & verification"></p>

# AI Engineer — agent harnesses, evals & verification

I build AI systems that can be measured: LangGraph agents with tools and human-in-the-loop, read-only MCP servers, OWASP LLM Top 10 guardrails, and agent trace/cost tooling. Based in Astana, Kazakhstan.

## Flagship projects

| Project | What it is | Proof |
| --- | --- | --- |
| **[nimbus-support-agent](https://github.com/yqecea/nimbus-support-agent)** | LangGraph support agent: RAG over 12 docs, SQLite account lookup, policy-checked refunds with human approval, thread memory, citation repair, Streamlit demo. | 24-case eval harness; baseline **4/24 → 24/24** end-to-end with the improved agent. Python, LangGraph. |
| **[repo-lens-mcp](https://github.com/yqecea/repo-lens-mcp)** | Read-only TypeScript MCP server (stdio) for repository intelligence: file search, bounded reads, git metadata, eval metrics. | 4 tools, 3 resources + file template, 3 prompts; root jail; **65 tests** including a real stdio SDK client. |
| **[guardrail-lab](https://github.com/yqecea/guardrail-lab)** | Reproducible OWASP LLM Top 10 attack/defense lab for a fictional support copilot: 15 cases across all 10 categories. | Scripted baseline **15/15 → 0/15** attacks; live `gemini-2.5-flash` **25/45 → 0/45**. Python, no API key needed for the offline run. |

## Key projects

- **[oysana/lam-stack](https://github.com/oysana/lam-stack)** — deterministic control runtime for AI coding agents: 7 gated seams, 13 skills, 17 seeded anti-slop cases, published raw evals. `v0.1.0`
- **[oysana/hermes-os](https://github.com/oysana/hermes-os)** — public map and check suite for a four-profile Hermes agent setup: one Telegram gateway, T3 inner loop, shared memory, generated setup map.
- **[sessionlens](https://github.com/yqecea/sessionlens)** — browser-only agent trace and token-cost debugger for Claude Code, Codex CLI, and Hermes transcripts. Zero upload; [live demo](https://yqecea.github.io/sessionlens/).
- **[skill-doctor](https://github.com/yqecea/skill-doctor)** — zero-dependency linter for agent skill directories across `.claude`, `.agents`, `.pi`, `.codex`, `.gemini`, `.opencode`, `.hermes` layouts; ships with a GitHub Action.
- **[harness-kit](https://github.com/yqecea/harness-kit)** — architecture notes for running parallel coding agents without shipping slop: outer/inner loops, verification gates, proof-of-work ledger.
- **[gem-swarm](https://github.com/yqecea/gem-swarm)** — multi-agent orchestration extension for Gemini CLI: 20 specialist agent definitions, 13 commands, 63 skills.

## Selected open-source contributions

- [langchain-ai/langgraphjs #3611](https://github.com/langchain-ai/langgraphjs/pull/3611) — keep `recursionLimit` for conditional edge paths.
- [PrimeIntellect-ai/verifiers #3259](https://github.com/PrimeIntellect-ai/verifiers/pull/3259) — retry node and prime-agent downloads in shell.
- [microsoft/PyRIT #5295](https://github.com/microsoft/PyRIT/pull/5295) — report compressed files with their own MIME type.

<p align="center"><a href="https://yqecea.github.io">hub</a> &nbsp;·&nbsp; <a href="https://yqecea.github.io/portfolio">portfolio</a> &nbsp;·&nbsp; <a href="mailto:yqecea@gmail.com">email</a></p>
