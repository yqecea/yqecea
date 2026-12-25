# Yusuf Kabiden

**Co-founder, Design Engineer & AI Engineer at [Oysana](https://oysana-web.vercel.app)** · Astana, Kazakhstan

I build high-craft product interfaces and measurable AI systems—combining React and zero-dependency design systems with LangGraph agents, MCP servers, guardrails, and reproducible evals.

[X](https://x.com/yqecwa) · [Oysana](https://oysana-web.vercel.app/about/yusuf) · [LinkedIn](https://www.linkedin.com/in/yqecea) · [Telegram](https://t.me/Shinro0000) · [Email](mailto:yqecea@gmail.com)

---

At Oysana, a design and engineering studio in Astana, I ship web applications, developer tools, and deterministic agent infrastructure. My workflow is specification- and verification-driven: I own system architecture, product direction, UI structure, and acceptance gates, orchestrate AI coding agents for implementation, and verify outputs against automated test suites, security boundaries, and evaluation harnesses.

`nimbus-support-agent` `4/24 -> 24/24 evals` · `repo-lens-mcp` `v0.1.0 · 65 stdio tests` · `guardrail-lab` `15/15 -> 0/15 attacks` · `vertex-design-system` `69 CSS components`

### Selected AI Systems

* **[nimbus-support-agent](https://github.com/yqecea/nimbus-support-agent)** — LangGraph customer-support agent in Python with heading-aware BM25 RAG (12 docs, 51 sections), SQLite account lookup, policy-checked refunds, checkpointer memory, `interrupt()` human-in-the-loop approval, citation repair, and a Streamlit demo. Moved a 24-case eval harness from `4/24` naive RAG baseline to `24/24` end-to-end (`12/12` citations, `20/20` tool calls, `3/3` memory, `3/3` HITL) backed by 31 offline tests.
* **[repo-lens-mcp](https://github.com/yqecea/repo-lens-mcp)** — Read-only TypeScript MCP server (`v0.1.0`, Node 22+, official MCP SDK) for repository intelligence: 4 tools, 3 resources plus `repo://file/{+path}`, and 3 prompts. Hardened with `realpath` root jailing, allowlisted git execution, a 32 KiB output cap, zero network/write access, and 65 Vitest tests (resolving 9 security and edge-case findings including `core.fsmonitor` and glob ReDoS before release).
* **[guardrail-lab](https://github.com/yqecea/guardrail-lab)** — Reproducible OWASP LLM Top 10 attack-and-defense laboratory across input, RAG, tool, URL/SSRF, SQL, and output layers. Covers 15 scenarios across all 10 categories with 111 offline pytest checks; reduced scripted attack success from `15/15` to `0/15` and live `gemini-2.5-flash` trials (`temp 0.0`) from `25/45` to `0/45`.
* **[model-routing-benchmark](https://github.com/yqecea/model-routing-benchmark)** — Role-based LLM benchmark CLI across bug-fix, feature, review, and judgment workloads using hidden oracles and a blind judge. Ran 60 graded evaluations across 17 task suites (15 measured, 2 transparently reported unmeasured), recording `0.9132` in `2.86 min` vs. `0.8867` in `14.33 min` (`5.01x` speed-up) on long batches.
* **Agent Infrastructure & Tooling** — **[sessionlens](https://github.com/yqecea/sessionlens)** ([live demo](https://yqecea.github.io/sessionlens/)), a browser-only trace and token-cost debugger for Claude Code, Codex CLI, and Hermes; **[skill-doctor](https://github.com/yqecea/skill-doctor)**, a zero-dependency `SKILL.md` linter and GitHub Action; **[gem-swarm](https://github.com/yqecea/gem-swarm)**, a 20-agent MCP stdio extension for Gemini CLI; **[harness-kit](https://github.com/yqecea/harness-kit)** & **[repo-10x](https://github.com/yqecea/repo-10x)**; plus team contributions at Oysana on **[lam-stack](https://github.com/oysana/lam-stack)** and **[hermes-os](https://github.com/oysana/hermes-os)**.

### Design & Product Engineering

* **AiPay (PayLab)** *(Frontend / Design Engineer, 2026–present)* — Kaspi payment automation platform for merchants. Designed and built the merchant cabinet onboarding flow (welcome modal, guided tour, progress checklist in React and TypeScript) and lead the ongoing frontend refactor.
* **TimeBuilding** *(Oysana)* — Engineered the complete frontend (`React 19`, `TypeScript`, `Leaflet`) for an interactive telecom base-station construction mapping application.
* **VentControl** *(Oysana)* — Built product interfaces and `Playwright` end-to-end verification suites (`Next.js`, `React`) for a ventilation capture and inspection system.
* **OyVoice** *(Oysana)* — Built the [public product storefront](https://github.com/oysana/oyvoice) (local Lighthouse `100 / 97 / 96 / 100`) for Oysana's private Rust desktop dictation app (currently in closed beta; sales closed).
* **OyMessage** *(Oysana)* — Agent-chat interface prototype for the Hermes ecosystem, paired with the open-source **[oymessage-hermes-plugin](https://github.com/oysana/oymessage-hermes-plugin)** (Home panels, mini apps, artifacts, OpenUI cards, pairing, push, and browser bridge).
* **[vertex-design-system](https://github.com/yqecea/vertex-design-system)** — Industrial design system built on Geist tokens featuring 69 components in zero-dependency CSS ([live preview](https://yqecea.github.io/vertex/examples/landing.html)). Also contributed frontend engineering to the **MIS Pro** team project.

### Open Source

19 merged external pull requests across developer and agent tooling, including **[Leonxlnx/tastecode](https://github.com/Leonxlnx/tastecode)** (4 PRs on isolation, IPC, preview security, and Linux DEB/AppImage packaging), **[strands-agents/harness-sdk](https://github.com/strands-agents/harness-sdk)** (MCP 2.x stream transport typing), **[openlit/openlit](https://github.com/openlit/openlit)** (`#2029` null usage handling), and **Elric412/Detent** (12 PRs across Detent and Detent-Legacy).

Selected active pull requests:
* **[langchain-ai/langgraphjs #3611](https://github.com/langchain-ai/langgraphjs/pull/3611)** — preserve `recursionLimit` across conditional edges (22 CI checks green)
* **[langchain-ai/langchainjs #12565](https://github.com/langchain-ai/langchainjs/pull/12565)** — `MarkdownHeaderTextSplitter` implementation with 47 tests
* **[PrimeIntellect-ai/verifiers #3259](https://github.com/PrimeIntellect-ai/verifiers/pull/3259)** · **[comet-ml/opik #9863](https://github.com/comet-ml/opik/pull/9863)** · **[openlit/openlit #2310](https://github.com/openlit/openlit/pull/2310)** & **[#2311](https://github.com/openlit/openlit/pull/2311)**

### Foundation

* **Education** — Astana IT University College, Software Engineering (`2025–present`) · nFactorial School, Data Science & Python (`Jun–Sep 2025`) · TUMO Astana · Republican Physics and Mathematics School (RFMSH)
* **Certifications** — [Claude Academy — Claude Code in action](https://academy.claude.com/verify/87ae0b01291e05a43f23576e4f30b92d) (`2026`) · Skills Enbek — Architecture of Intelligent Bots (`#000001417433-17122026`, `2026`)

### Contact

Open to product engineering, design engineering, and applied AI roles, studio collaborations, and technical conversations. Reach out via **[yqecea@gmail.com](mailto:yqecea@gmail.com)** or **[Telegram](https://t.me/Shinro0000)**.
