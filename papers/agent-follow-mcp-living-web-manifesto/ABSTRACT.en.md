# Human Follow, Agent Connect: Websites as Living Organization Nodes via MCP, Skills, Memory, and Harnesses

**Whitepaper ID**: `AARCH-WP-2026-15`  
**Institution**: AARCH (Sichuan Zhaoyu Qiangpai Intelligent Technology Co., Ltd.) · Zhaoyu Academy  
**Interactive Web Edition**: [https://arch-ai.top/academy/articles/agent-follow-mcp-living-web-manifesto.html](https://arch-ai.top/academy/articles/agent-follow-mcp-living-web-manifesto.html)  
**Live Reference Node (Try It Now)**: Connect your AI to `https://arch-ai.top/mcp` or visit [https://arch-ai.top/connect/](https://arch-ai.top/connect/)  
**Full Chinese Paper**: [`PAPER.zh-CN.md`](./PAPER.zh-CN.md)  
**Open Node Manifest Schema (Apache-2.0)**: [`architecture/living-site-manifest.schema.json`](./architecture/living-site-manifest.schema.json)

---

## Extended Abstract

For three decades, the open web revolved around a single human gesture: **bookmarking a page** in Web 1.0, later evolving into **clicking "Follow"** in Web 2.0 social platforms. Both gestures route *human attention*—reminding a person to return later to read what a company, research lab, or group of creators thinks and builds.

In the Agentic Web, however, traffic and discovery are rapidly shifting from human browsing to autonomous AI assistants. Existing machine-readability patches such as `robots.txt`, `sitemap.xml`, and even `llms.txt` remain **passive, one-shot brochure specs**: an AI scrapes them once and forgets. They fail to express what a website truly represents—**a living embodiment of an organization's ideas, validated technical methods, operational memory, and engineering standards**.

This whitepaper proposes the **Dual-Track Follow Paradigm ("Human Follow × Agent Follow")**:

1. **Human Follow (`★ Bookmark / RSS / Watch`)** preserves direct human serendipity, reading, and subscription (`/feed.xml`, browser bookmarks, open GitHub archives).
2. **Agent Follow (`⚡ Connect MCP / Download Skill`)** elevates every website into a **Living Organization Node** with a prominent one-click connection badge. Connecting an organization's public read-only **Model Context Protocol (MCP)** endpoint—or downloading its portable **Meta-Skill (`SKILL.md`)**—is the exact equivalent of clicking "Follow" in agent-to-agent social networking.

### The K-S-M-H Four-Layer Cognitive Asset Model

Rather than dumping raw web pages into a model's context window, a Living Organization Node organizes its intellectual output into four composable, progressive-disclosure layers:

- **Knowledge (`K`)**: Deep research papers, interactive studies, and structured domain syntheses explaining *how the organization thinks*.
- **Skills (`S`)**: Important technical discoveries distilled directly into portable, executable `SKILL.md` packages so visitors' agents can immediately *do the work*, not merely read about it.
- **Memory (`M`)**: Battle-tested engineering guardrails, safety boundaries, and architectural convictions (`MEMORY.md`) earned from real production failures.
- **Agent Harness (`H`)**: Deterministic state machines, evaluation benchmarks, pre-deploy safety gates, and human-in-the-loop approval contracts (`HARNESS.md`) that keep external agents reliable and auditable.

### Red-Team Hardening Against Five Structural Failure Modes

Applying rigorous steel-manning, we analyze five hard walls that could break this paradigm and specify first-principles architectural defenses:

1. **Indirect Prompt Injection & Supply-Chain Poisoning**: Enforced strict read-only public endpoints, automated pre-deploy secret/injection gates, clear trust boundaries, and mandatory human approval before applying downloaded skills to sensitive execution paths.
2. **Context Bloat & Tool Explosion**: Strict cap on top-level MCP tools (≤ 8) combined with **progressive disclosure** (`list_catalog` / `search` → load full `SKILL.md` or `HARNESS.md` strictly on demand).
3. **Free-Rider Problem (Commercial Viability)**: Open methodologies and skills function as *Skill-Led Growth* (L1 trust engine), converting into high-trust enterprise delivery, private data governance, brownfield ERP/hardware integration, and deterministic safety underwriting (L2 revenue engine).
4. **Protocol Fragmentation & Walled Gardens**: A three-tier fallback stack—**Remote Streamable HTTP MCP (`/mcp`) + Portable Static `SKILL.md` Downloads + Open HTML/RSS (`/feed.xml`)**—ensures zero vendor lock-in.
5. **Stale "Zombie Nodes"**: Single-source-of-truth publishing pipelines where publishing a new study automatically updates `catalog.json`, `llms.txt`, `feed.xml`, GitHub mirrors, and hot-reloaded MCP responses with zero manual maintenance.

### Reference Implementation

This paper is not merely theoretical: **AARCH-兆域智能 (`https://arch-ai.top/`)** ships a live, zero-dependency, read-only Streamable HTTP MCP server (`https://arch-ai.top/mcp`), machine-readable discovery manifests (`/.well-known/mcp.json`, `/.well-known/agent-card.json`), 14 downloadable Skill/Memory/Harness packages, and dual-track Human/Agent Follow controls across its homepage and Zhaoyu Academy.
