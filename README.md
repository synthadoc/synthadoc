# Synthadoc

```
      .-+###############+-.
    .##                   ##.
   ##    .----.   .----.    ##
  ##    /######\ /######\    ##
  ##    |######| |######|    ##
  ##    | [SD] | | wiki |    ##
  ##    |######| |######|    ##
  ##    \######/ \######/    ##
   ##    '----'   '----'    ##
    '##                   ##'
      '-+###############+-'

       S Y N T H A D O C
    Community Edition  v1.6.0
  ────────────────────────────────
  Domain-agnostic LLM wiki engine
```

**Document version: v1.6.0**

**An LLM wiki you can trust and operate: compiled at ingest, cited to the source line, governed by an audit trail and spend limits, and kept accurate by agentic maintenance. Built for solo users and enterprises alike.**

> Built for individuals, small teams, and large organizations who need a knowledge base that stays accurate as documents accumulate. From v1.6.0 a team can share it behind sign-in, roles and HTTPS: [see how](#share-it-with-your-team).


Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, and AI session transcripts (.jsonl) — and uses an LLM to synthesize them into a persistent, structured wiki. Cross-references are built automatically, contradictions are detected and surfaced, orphan pages are flagged, and every answer cites its sources. Outputs are stored as local Markdown files, ensuring seamless integration and autonomous management within [Obsidian](https://obsidian.md) or any wiki-compliant ecosystem.

<a name="what-sets-synthadoc-apart"></a>

## What Sets Synthadoc Apart

Compiling documents into a wiki is the starting point. What decides whether you can rely on that wiki a year from now is what happens after ingest. Synthadoc builds that in, with no add-ons:

| | What you get | Learn more |
| --- | --- | --- |
| **An audit trail for everything** | Every ingest, query, lifecycle change and cost event is written to an immutable `audit.db`, with the source hash, token counts and timestamps. You can always answer *what changed, when, and what did it cost* | Audit features |
| **Spend you control** | Soft-warn and hard-gate cost thresholds, a 3-layer cache, and a small model (Claude Haiku 5.5, DeepSeek or MiniMax) that is enough for every task. Measured with Haiku 5.5: ingesting 17 pages costs about 4 cents | Choosing a model |
| **A wiki that maintains itself** | Nine conversational maintenance workflows: contradiction, orphan, broken-citation and content-health resolvers, stale-page re-ingest, wikilink repair, scaffold regeneration. Each one previews a diff, waits for your confirmation before writing, and can be rolled back | Agentic workflows |
| **Every claim traceable** | A `^[file:L-L]` citation on every claim, a Source Viewer in Obsidian, and an on-demand check that each claim is actually supported by the lines it cites | Citation faithfulness |
| **Query across your wikis** | One question fans out across every registered wiki, with knowledge-gap detection and citations that name the wiki they came from | Cross-wiki queries |
| **Built for scale and recovery** | Hybrid keyword and semantic search with a published benchmark, a graph that opens a 5,000-page wiki as named clusters, and a resumable job queue that survives a crash | Job queue |
| **Open and integrable** | Full REST API, a 12-tool MCP server, hooks, Docker image, single-zip backup and restore, plain Markdown with OKF export, AGPL-3.0 licence | MCP server, Docker |
| **Hardened input and a security policy** | Source text is sanitised before any LLM call, file access is confined to the wiki root, and vulnerabilities are reported privately | Source sanitizer, SECURITY.md |
| **Sign-in, roles and HTTPS** | Opt-in sign-in for a shared wiki: four roles (viewer, contributor, operator, admin), passwords and API keys, a loopback-only admin key, and built-in HTTPS or a proxy | Authentication handbook, threat model |

For the capability-by-capability comparison with typical RAG, Gemini Notebook (formerly NotebookLM) and Notion AI, see [Why Synthadoc?](#why-synthadoc).

<a name="share-it-with-your-team"></a>

## Share It with Your Team: Sign-in, Roles and HTTPS

**New in v1.6.0.** Synthadoc started as a local-first tool for one person. It is now also a knowledge platform that a team or an organization can share, with the access control, encryption and deployment options that sharing needs. Local-first is still the default: nothing changes until you turn sign-in on with one line, `[auth] enforce = true`.

| Use case | What it looks like |
| --- | --- |
| **A team or department on a private network** | One server on the intranet or in a private cloud. Colleagues sign in to the web UI with their own account, and scripts, CI and other programs use an API key, each with the role that fits their job. The wiki, its sources and its audit trail stay inside the organization |
| **Domain knowledge hosted for partners, vendors and customers** | One wiki on a cloud server, private or public, that outside parties reach over HTTPS. Give each person an account with the lowest role that does their work: a vendor asks questions (viewer), a partner adds sources that your team reviews (contributor) |
| **Automation and AI clients** | CI jobs, scripts and MCP clients such as Claude use API keys, one per client, that can be revoked at any time |

**What you get**

- **Role-based access.** Four roles, each a superset of the one before: *viewer* (ask and read), *contributor* (also ingest sources, without `--force`), *operator* (also run maintenance and promote or discard staged pages) and *admin* (also users, keys, audit log, costs and policies). Every API route, MCP tool and chat action is checked against the caller's role, and anything not classified is refused.
- **Sign-in for people, keys for programs.** Password accounts with temporary passwords that must be changed at first use and a sign-in throttle that slows guessing without locking anyone out. Named API keys with an expiry, a warning before they run out, and instant revocation.
- **Review before publication.** With a staging policy, new pages wait for an operator to promote or discard them, and the audit log records who decided. A reviewer approves only the text they opened.
- **Encrypted in transit.** Built-in HTTPS from a certificate and key in `config.toml` (TLS 1.2 or later, modern cipher suites only), or your own reverse proxy or tunnel.
- **Docker ready.** The image runs as any user id, keeps its state in a volume, and its health check reports a wiki whose sign-in storage is unusable. Checked on Linux with Docker (rootful and rootless) and Podman.
- **Accountability.** The audit log names who did what. Keys and passwords never appear in logs, and secrets in source URLs are masked wherever they are shown.
- **Cross-wiki with limits.** Per-peer keys for cross-wiki queries, and a *sensitive* wiki refuses reads from coordinators you have not allowed.

```bash
synthadoc user add --name dan --role admin -w my-wiki        # first admin; the password is asked twice
synthadoc stop -w my-wiki                                    # then set enforce = true under [auth] in my-wiki/.synthadoc/config.toml
synthadoc serve -w my-wiki                                   # web UI now asks for sign-in; API calls need a key
synthadoc key create --name ci-ingest --role contributor --expires 90d -w my-wiki
```

**Working on your own?** Leave `[auth] enforce` off, which is the default. Synthadoc stays local-first, with no accounts, roles or sign-in, exactly as before.

Start with the authentication handbook (concepts, roles, setup in order, TLS, Docker, operating it, upgrading from 1.5.x), then the threat model for what it protects against and the limits we accept. For containers, see Docker deployment.

---
## Table of Contents

- [Share It with Your Team](#share-it-with-your-team)
- [Who Is It For?](#who-is-it-for)
- [Inspiration and Vision](#inspiration-and-vision)
- [Problems Addressed](#problems-addressed)
- [Why Synthadoc?](#why-synthadoc)
- [Architecture](#architecture)
- [What's Included](#whats-included)
- [Install](#install)
- [Quick-Start Guide](#quick-start-guide)
- [Creating Your Own Wiki](#creating-your-own-wiki)
- [Configuration](#configuration)
- [Command Reference by Use Case](#command-reference-by-use-case)
- [Administrative Reference](#administrative-reference)
---

## Who Is It For?

Synthadoc scales from a single researcher to a company-wide knowledge platform:


| Team size               | Typical use case                                                                                                                                                                                                                                                                                    |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Solo / 1–2 people**  | Personal research wiki, freelance knowledge base, indie hacker documentation - run it free on Gemini Flash or a local Ollama model with zero ongoing cost                                                                                                                                           |
| **Small team (3–20)**  | Centralized internal knowledge base for startups and departments that aggregates diverse individual data sources into a unified, high-integrity wiki. The system automatically resolves contradictions and scales autonomously, ensuring organizational intelligence grows in tandem with your team |
| **Medium / enterprise** | Compliance-sensitive knowledge bases that must stay local; per-department wikis on separate ports; audit trail for every ingest and cost event; hook system for CI/CD integration; local request traces and structured logs for operations                                                                                 |

**Built for large wikis.** Measured on wikis of thousands of pages: keyword search finds the pages for an answer in about 20 ms at 2,000 pages; semantic search, on by default for new wikis when installed, puts the right page in the top 5 for 70% of questions asked in your own words, up from 48%; and the knowledge graph opens a 5,000-page wiki as a clickable overview of named topic clusters in about 6 seconds.

![Knowledge graph of a 5,000-page wiki: one bubble per topic cluster, named after its main pages, with a clickable list of clusters below](docs/png/synthadoc-graph-cluster-overview.png)
*The web UI's Graph tab on a 5,000-page test wiki: 100,801 links summarised as 24 named clusters. Click a cluster to see its pages. How it works*

No cloud account. No vendor lock-in. The wiki is plain Markdown — open it in any editor, back it up with git, sync it with any cloud drive.

---

## Inspiration and Vision

> *"The LLM should be able to maintain a wiki for you."*
> — Andrej Karpathy, [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

Most knowledge-management tools retrieve and summarize at query time. Synthadoc inverts this: it **compiles knowledge at ingest time**. Every new source enriches and cross-links the entire corpus, not just appends a new chunk. The wiki is the artifact — readable, editable, and browsable without any tool running.

**Long-term alignment:**


| Direction                | How Synthadoc moves there                                                                                                                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Agent orchestration      | Orchestrator dispatches parallel ingest, query, and lint sub-agents with cost guards and retry backoff                                                                                                                                            |
| Sub-agent skills/plugins | Featuring a 3-tier lazy-load capability system, the platform allows for the injection of custom skills and hooks via a plug-and-play interface, ensuring core stability is never compromised during extension                                     |
| LLM wiki vs. RAG         | Pre-compiled structured knowledge beats query-time synthesis for contradiction detection, graph traversal, and offline access                                                                                                                     |
| CLI / HTTP               | A unified interface via CLI and RESTful endpoints, the system streamlines full-spectrum integration: from data ingestion and querying to automated linting, security auditing, and job orchestration                                              |
| Local-first              | By default all data stays on your machine, with localhost-only network binding and no cloud dependency except the LLM API itself. Working alone, leave sign-in off and nothing changes                                                            |
| Shared domain knowledge  | A wiki becomes a knowledge base a team or an organisation shares: sign-in with four roles, named API keys, review before publication, HTTPS and Docker, so one LLM-compiled wiki can serve many people on your own server, private cloud or public cloud, with your data and your choice of LLM provider |
| Provider choice          | LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (DashScope), local Ollama and Qwen, and coding-tool CLI providers (Claude Code, Opencode) — no API key required if you already have a subscription. A small model (Claude Haiku 5.5, DeepSeek, or MiniMax with thinking disabled) is sufficient for every use case |

---

## Problems Addressed

RAG retrieves document chunks at query time. Synthadoc **compiles** knowledge at ingest — synthesising sources into a linked, audited wiki graph so contradictions are caught, claims are traced to sources, and the artifact survives outside the tool.


| Problem                                   | Synthadoc approach                                                                                                               |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Contradictions blended silently**       | Ingest-time conflict detection; page flagged`status: contradicted`; auto-resolve or queue for human review                       |
| **No links between related content**      | `[[wikilinks]]` auto-built on every ingest pass; weighted graph (wikilink + co-source signals) with Louvain clustering in web UI |
| **Orphan pages never surfaced**           | Lint reports unreferenced pages with ready-to-paste index entries                                                                |
| **LLM output can be overconfident**       | Adversarial second-LLM pass flags overstated claims, unsupported superlatives, and contestable facts per page                    |
| **Claims lack source traceability**       | `^[file:L-L]` citation on every claim; Source Viewer in Obsidian; PDF page resolution; broken-citation lint                      |
| **Knowledge lifecycle invisible**         | 5-state machine (`draft → active → contradicted / stale → archived`); auto-transitions via lint; immutable event log          |
| **Repeat ingest is expensive**            | 3-layer cache (embedding, LLM, provider prompt) — repeat lint on unchanged pages costs near-zero tokens                         |
| **Knowledge locked in proprietary tools** | Plain Markdown + YAML frontmatter; [OKF v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) compatible; fully offline-readable in any editor                                     |
| **Wiki structure drifts with growth**     | `scaffold` lets the wiki keep up with its own growth: it regenerates the index categories, AGENTS.md and purpose.md from current content, on demand or on a schedule, without touching linked pages or your own text |
| **Migration requires full re-ingestion**  | Single-zip backup + restore with port/domain rewriting; no re-ingestion needed                                                   |
| **Cost and compliance exposure**          | Your data stays on your own machine or server (localhost-only by default; sign-in, roles and HTTPS when shared); per-job token+cost log; configurable soft-warn and hard-gate thresholds |

> **Citation quality:** Generated pages include inline citations linking every claim to its source lines. Pages without citations trigger a model-compatibility warning — use Gemini 2.5 Flash or higher for reliable citation annotation.
>
> **Active page protection:** Pages promoted to `active` status are protected — sources that contradict them are flagged for review rather than overwriting the human-reviewed content.

---

## Why Synthadoc?

Every **Yes** below is a built-in feature — no add-ons or upgrades required.

### Knowledge Quality


| Capability                                                                                                                                                                                                                                                                                                          | Synthadoc | Typical RAG | Gemini Notebook | Notion AI |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------- | ---------- | --------- |
| **Ingest-time synthesis** — sources compiled into the wiki at ingest; not re-summarised at query time                                                                                                                                                                                | **Yes**   | No          | Partial    | No        |
| **Contradiction detection & resolution** — conflicting claims flagged `status: contradicted`; auto-resolve available; full conflict history                                                                                                      | **Yes**   | No          | No         | No        |
| **Adversarial claim review + gate** — concurrent second-LLM pass flags overstated claims, unsupported superlatives, and contestable facts per page; configurable gate auto-demotes pages that exceed the warning threshold to `contradicted` | **Yes**   | No          | No         | No        |
| **Claim-level provenance** — `^[file:L-L]` citation on every claim; Source Viewer in Obsidian; PDF page resolution; broken-citation lint                                                                                               | **Yes**   | No          | Partial    | No        |
| **5-state lifecycle machine** — `draft → active → contradicted / stale → archived`; auto-transitions via lint; immutable event log; cascade link cleanup on archive; only `active` and `stale` pages enter the BM25 search index                | **Yes**   | No          | No         | No        |
| **Pre-LLM source sanitizer** — strips zero-width chars, bidi overrides, hidden HTML, and instruction-override phrases before any LLM call                                                                                                                            | **Yes**   | No          | No         | No        |

### Knowledge Structure


| Capability                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Synthadoc | Typical RAG | Gemini Notebook | Notion AI |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- | ----------- | ---------- | --------- |
| **Weighted knowledge graph + D3 visualisation** — `[[wikilinks]]` auto-built at ingest; co-source edges connect pages compiled from the same document; edge thickness reflects combined weight; dashed edges for co-source-only relationships; Louvain cluster colouring; click node to query; **scales to thousands of pages** — wikis over 300 pages open on a cluster overview (named clusters, click to drill in), 5,000 pages in ~6 s at 60 fps; Obsidian graph panel: same graph inside Obsidian via Canvas, type filter, click node to open page | **Yes**   | No          | Partial    | No        |
| **Orphan page detection** — unreferenced pages surfaced by lint with ready-to-paste index entries                                                                                                                                                                                                                                                                                             | **Yes**   | No          | No         | No        |
| **Query-scoped routing** — ROUTING.md maps wiki branches to page slugs; queries auto-select relevant branches; new pages auto-slotted                                                                                                                                                                                                                                            | **Yes**   | No          | No         | No        |
| **Candidates staging** — ingest pages to a staging area first; review, promote, or discard before they enter the live wiki                                                                                                                                                                                                                                                          | **Yes**   | No          | No         | No        |
| **Self-improving scaffold** — as sources keep arriving, the wiki re-derives its own structure from what it now contains: index categories, the AGENTS.md/CLAUDE.md/GEMINI.md guides and purpose.md, on demand or on a schedule; your own text and protected pages are never overwritten                                                                                            | **Yes**   | No          | No         | No        |
| **Domain templates** — 30 fully-authored templates (finance, technology, healthcare, legal, and more) so you start with the right agent guidelines, routing, and structure from day one                                                                                                                                                                                                                                    | **Yes**   | No          | No         | No        |

### Search & Query


| Capability                                                                                                                                                                                                                                          | Synthadoc          | Typical RAG | Gemini Notebook | Notion AI |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ----------- | ---------- | --------- |
| **Query decomposition + gap detection** — compound questions split into parallel BM25 sub-queries; thin results trigger a knowledge-gap callout with suggested web searches              | **Yes**            | Partial     | No         | No        |
| **BM25 TF fallback + compound identifier search** — reliable results on small corpora (IDF collapse → TF fallback); underscore identifiers expanded at index and query time so `capex growth` matches `capex_growth` | **Yes**            | No          | No         | No        |
| **Web search → wiki pages** — Tavily search fans out into parallel URL ingest jobs; gap callout in web UI suggests searches inline                                                | **Yes**            | No          | Yes        | Partial   |
| **Semantic search** — on by default for new wikis when installed (`pip install "synthadoc[vectors]"`, built into the Docker image): BM25 fused with local embeddings (`BAAI/bge-small-en-v1.5`); Chinese/Japanese/Korean text stays on keyword search; finds pages asked about in your own words, keeps exact-name precision (benchmark)| **Yes**            | Varies      | Yes        | Yes       |
| **Streaming output + query cache** — token-by-token streaming; cache key = question + wiki version; auto-invalidates on ingest or lifecycle change                                        | **Yes**            | Partial     | Partial    | Partial   |
| **Proportional context budget** — sources allocated proportionally to model context window (60 % wiki / 20 % history / 15 % system / 5 % index); replaces fixed top-N cap                         | **Yes**            | No          | No         | No        |
| **Cross-wiki federation** — `synthadoc query --cross-wiki` fans out a single query across all registered running wikis; LLM auto-routes to relevant wikis; knowledge-gap detection with wiki-aware suggested searches across the federation (v1.5.2); `[[wiki-name::PageTitle]]` citation pills; amber offline banner when a target wiki is unreachable; graceful degradation when wikis are offline | **Yes**            | No          | No         | No        |

### Interfaces & Integration


| Capability                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Synthadoc | Typical RAG | Gemini Notebook | Notion AI |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------- | ---------- | --------- |
| **Obsidian integration** — native plugin: ingest modal, streaming query, lint report, lifecycle controls, context pack builder, provenance viewer, export modal, **knowledge graph panel** (Canvas force graph, type filter, hover tooltip, click-to-open page); **background vault monitoring** (auto-snapshot on every file save, 2 s debounce, dedup so unchanged saves are free); Reading View set as default on install so citation chips are visible immediately | **Yes**   | No          | No         | No        |
| **Web chat UI** — `synthadoc web`: streaming answers, session sidebar, multi-turn history, knowledge-gap callouts, knowledge graph tab, **light/dark/system theme toggle**                                                                                                                                                                                                                                                                                                                                       | **Yes**   | No          | Yes        | Yes       |
| **MCP server** — 12 tools; Claude Desktop (stdio), Claude Code (SSE), n8n/LangGraph (HTTP/SSE); brain+memory architecture; no double-LLM cost for reads                                                                                                                                                                                                                                                                                                                                                     | **Yes**   | No          | No         | Yes       |
| **Context packs** — goal → sub-questions → token-budget evidence pack; REST + MCP callable; paste into any LLM chat as grounded context                                                                                                                                                                                                                                                                                                                                   | **Yes**   | No          | No         | No        |
| **Export formats** — `llms.txt`, `llms-full.txt`, GraphML, JSON (provenance + lifecycle), OKF v0.3 bundle; lifecycle-filtered; zero extra LLM calls                                                                                                                                                                                                                                                                                                                             | **Yes**   | No          | Partial    | No        |
| **Multi-platform agent skill files** — `AGENTS.md` (Codex/OpenCode), `CLAUDE.md` (Claude Code), `GEMINI.md` (Gemini CLI); all include full CLI quick-reference, domain guidelines, MCP tool table; regenerated by `scaffold`                                                                                                                                                                                                                                                             | **Yes**   | No          | No         | No        |
| **Standalone document skills** — the built-in skills (docx, xlsx, pptx, pdf, url, youtube, web search, markdown, session) install into Claude Code with `npx skills add` and run on their own: no wiki, no server, no Synthadoc engine                                                                                                                                                                                                                      | **Yes**   | No          | No         | No        |

### Content Sources


| Capability                                                                                                                                                                                                                        | Synthadoc | Typical RAG | Gemini Notebook | Notion AI |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ----------- | ---------- | --------- |
| **Multi-format ingest** — PDF, DOCX, PPTX, XLSX/CSV, Markdown, TXT, images (vision), web URLs, YouTube transcripts, AI session transcripts (.jsonl)                                            | **Yes**   | Varies      | Partial    | Partial   |
| **Web search decomposition** — broad topics decomposed into focused Tavily keyword searches; results merged and deduplicated                                     | **Yes**   | No          | Partial    | Partial   |
| **YouTube transcript ingest** — timestamped transcript + executive summary; no API key; auto-generated captions supported                                      | **Yes**   | No          | Yes        | No        |
| **Multilingual / CJK queries** — Chinese, Japanese, Korean — no false knowledge gaps                                                                                                               | **Yes**   | Limited     | No         | No        |
| **Multiple LLM providers + coding tools** — Gemini, Groq, Qwen, MiniMax, DeepSeek, Anthropic, OpenAI, Ollama, Kimi; Claude Code and Opencode (no API key needed) | **Yes**   | No          | No         | No        |

### Operations & Trust


| Capability                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Synthadoc | Typical RAG              | Gemini Notebook | Notion AI                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ------------------------ | ---------------------- | --------------------------------------------------------------------------------------------------- |
| **Local-first + offline artifact** — source documents never leave your machine; compiled wiki is plain Markdown, fully readable offline in any editor without the server                                                                                                                                                                                                                                                                                                                                                                                                                       | **Yes**   | Varies                   | No                     | Partial                                                                                             |
| **Portable backup / restore** — single zip: wiki pages + audit/lifecycle DB + config; port and domain rewriting on restore; migrate machines without re-ingesting                                                                                                                                                                                                                                                                                                                                                                                         | **Yes**   | No — re-ingest required | No — AI metadata lost | No                                                                                                  |
| **Lifecycle content snapshots + rollback** — page body captured at every lifecycle transition (manual CLI/Obsidian, lint-driven auto-transition, or Obsidian vault save); deduplicated so unchanged saves cost nothing; browse per-page version history with `lifecycle history` (newest-first, with reason); restore any prior version with `lifecycle rollback`; rollback saves the current body first so it is always undoable                                                                                             | **Yes**   | No                       | No                     | Partial — Notion has time-based edit history (plan-gated, no lifecycle tie, no auditable rollback) |
| **Cost guard + full audit trail** — per-job token + cost log; soft-warn and hard-gate thresholds; `audit citations` validates every claim citation; immutable event log                                                                                                                                                                                                                                                                                                                                                              | **Yes**   | No                       | No                     | No                                                                                                  |
| **Citation faithfulness audit** — on-demand LLM verification that each claim's text is actually supported by its cited source lines; per-page result cache with staleness detection; findings surfaced in the Obsidian source viewer                                                                                                                                                                                                                                                                                          | **Yes**   | No                       | No                     | No                                                                                                  |
| **Resumable job queue + retry** — every ingest/lint job persisted with status and error; batch a hundred documents and resume after a crash                                                                                                                                                                                                                                                                                                                                                                                                                     | **Yes**   | No                       | No                     | No                                                                                                  |
| **Custom skills + CI hooks** — subclass `BaseSkill` for new file formats; 2 hook events (`on_ingest_complete` + `on_lint_complete`); example git auto-commit hook included; blocking hooks can gate operations                                                                                                                                                                                                                                                                                                                                                | **Yes**   | Limited                  | No                     | No                                                                                                  |
| **Per-source truncation flag** — `--max-source-chars` caps any source (PDF, DOCX, web page, plain text) before the LLM call; truncated sources flagged with `truncated: true` in frontmatter and warned in lint output                                                                                                                                                                                                                                                                                                                         | **Yes**   | No                       | No                     | No                                                                                                  |
| **Docker deployment** — official `chenp/synthadoc` image (amd64 + arm64); one container per wiki with HTTP API, Web UI, and MCP on one port; Compose recipes for multi-wiki cross-wiki queries and an Ollama sidecar; non-root, secrets via `--env-file` only; startup log names the exact `-p` port mapping the container needs; sidebar shows your wiki's real name (`display_name`, or `SYNTHADOC_WIKI_NAME`); `templates sync` keeps `-w <name>` in `seeds.md`; `uninstall` finds wikis created by one-off containers | **Yes**   | Varies — usually DIY       | No                     | No                                                                                                  |
| **Security hardening + policy** — external file paths are off by default and set only in server config (`allow_external_paths`, immune to reverse-proxy spoofing); `/ingest` and `/analyse` confined to the wiki root; URL sources fetched through an SSRF guard (private, loopback and cloud-metadata addresses refused, `allow_private_urls` opt-in); CodeQL scanning, ReDoS and path-injection fixes, least-privilege CI tokens; private vulnerability reporting | **Yes**   | No                         | No                     | No                                                                                                  |
| **Team sharing on your own server** — sign-in with four roles (viewer, contributor, operator, admin), named API keys with expiry and instant revocation, an audit log of who did what, review before publication, and built-in HTTPS (TLS 1.2 or later) or your own proxy; runs on your machine, private cloud or public cloud, and is off by default so a solo wiki stays local-first                                                                    | **Yes**   | Varies — usually DIY       | Yes — hosted only      | Yes — hosted only                                                                                   |
| **Multi-wiki isolation** — each wiki on its own port with independent config, audit trail, and job queue; switch with `synthadoc use`                                                                                                                                                                                                                                                                                                                                                                                                                         | **Yes**   | No                       | Partial                | No                                                                                                  |
| **Agentic maintenance workflows** — nine conversational workflows (stale-page re-ingest, broken wikilinks fix, lint report, scaffold regeneration, **contradiction resolver**, **orphan resolver**, **broken citation resolver**, **content health resolver**) via web UI or `synthadoc workflow` CLI; confirm-before-act gate on all writes; graph sidebar chips trigger workflows with one click                                                                                                    | **Yes**   | No                       | No                     | No                                                                                                  |
| **Sensitive Data Retract** — scan all wiki pages for API keys, emails, SSNs, credit cards, and custom patterns; apply `[REDACTED]` in place; background scan is incremental (only pages modified since the last cycle are checked); server auto-scans ingested pages immediately after each ingest job completes; `--changed-only` CLI flag for incremental manual runs; `synthadoc retract status` captures the full retraction audit trail (slug, pattern names, counts — never the sensitive values themselves) | **Yes**   | No                       | No                     | No                                                                                                  |

### Business value


| Value                 | How                                                                             |
| --------------------- | ------------------------------------------------------------------------------- |
| **Faster onboarding** | New team members query the wiki instead of digging through documents            |
| **Audit trail**       | Every ingest recorded in`audit.db` with source hash, token count, and timestamp |
| **Cost control**      | Configurable thresholds; 3-layer cache reduces repeat spend                     |
| **Compliance**        | Local-first — source documents and compiled knowledge never leave your machine |
| **Extensibility**     | Hooks fire on every event; custom skills load without a server restart          |

---

## Architecture

![Synthadoc Architecture](docs/png/architecture-overview.png)

For full architecture details, data models, API reference, and plugin development guide see **docs/design.md**.

---

## What's Included

See docs/design.md — Appendix A: Release Feature Index for a full feature list by version.

---

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Synthadoc-x64.7z](../../releases) | Run installer → launch Synthadoc |
| **Linux x64** | [Synthadoc-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Synthadoc-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Quick-Start Guide

The **History of Computing** demo includes 11 pre-built pages, raw source files covering clean-merge, contradiction, and orphan scenarios, and a full walkthrough of key Synthadoc feature.

**Full step-by-step walkthrough: docs/user-quick-start-guide.md**

The guide covers:

1. Verify the demo server started (banner, health check)
2. Check the Synthadoc plugin — installed with the demo, it auto-installs Dataview
3. Open the vault in Obsidian
4. Review wiki structure and key files (index, purpose, AGENTS.md, dashboard)
5. Query the pre-built wiki — including knowledge gap detection
6. Batch ingest all demo source files
7. Run lint — auto-promote clean pages to active
8. Manage page lifecycle — 5-state machine (draft → active → stale/contradicted/archived), manual transitions, immutable audit trail
9. Resolve a contradiction
10. Fix an orphan page
11. Run the adversarial lint pass — flag overstated claims across all pages
12. Web search ingestion with automatic decomposition
13. Ingest a YouTube video
14. Enrich the wiki with scaffold (regenerate/update index, purpose, AGENTS.md)
15. Audit features (token cost, history, events)
16. Schedule recurring operations
17. Set up query-scoped routing with ROUTING.md
18. Stage and review candidate pages before promoting them
19. Build a context pack for grounded LLM prompts
20. Verify claim provenance — source-line citations, broken citation audit, global provenance table
21. Export your wiki — llms.txt, llms-full.txt, GraphML wikilink graph, agent-ready JSON with provenance and lifecycle history, OKF v0.3 bundle for zero-code agent consumption
22. Use the web chat UI — streaming answers, session-aware hint chips, citations in-browser
23. Query caching — understand how answers are cached and how to bypass with `--no-cache`
24. Knowledge graph — weighted edges (wikilink + co-source signals), explore clusters in the web UI Graph tab, click a node to query it; large wikis open on a cluster overview
25. Ingest an AI session transcript — turn Claude Code, Codex, or chat conversations into structured wiki pages
26. Agentic maintenance workflows — nine conversational workflows via web UI or CLI: re-ingest stale pages (bulk or by slug), scan and fix broken wikilinks, run lint and view the full report, run scaffold and regenerate wiki files, resolve contradicted pages interactively (diff shown before every write, human approval required), resolve orphaned pages by inserting natural wikilinks into related content, fix broken source citation markers, detect and repair content quality issues (duplicate sections, thin/empty sections, broken markdown structure) with LLM-assisted analysis — agent confirms before touching anything, streams inline progress
27. Scan and retract sensitive data — dry-run to surface API keys, emails, SSNs, credit cards, and custom patterns; apply redactions with a single confirmation; incremental `--changed-only` mode for recurring runs; audit trail records pattern names only (never the values)
28. Share the wiki — sign-in with four roles, API keys, review before publication, and HTTPS, for a team or a hosted wiki; leave it off and a solo wiki stays local-first

The appendices cover backup and restore (J), switching LLM providers (C), connecting Claude through MCP (I), cross-wiki queries (L), running the demo in Docker (M), semantic search (N) and the standalone skills (O).

---

## Creating Your Own Wiki

> **New to building your own wiki?** Work through the AquaFlow Capital Workshop Walkthrough first — a complete end-to-end workshop using a real M&A due-diligence wiki with pre-built pages, evaluation queries, and benchmark results. Once you are comfortable with the flow, come back here to build your own wiki from scratch.

### 1. Pick a template and install

Browse the 30 available templates across 9 categories and pick the one closest to your domain:

```bash
synthadoc templates list
```

Install with a template (example: consumer and competitive market research):

```bash
synthadoc install my-market-wiki --target ~/wikis --template research/market-research
synthadoc use my-market-wiki   # set as default — no -w needed from here on
```

If none of the 30 templates fits, install without one and provide a `--domain` description instead:

```bash
synthadoc install my-wiki --target ~/wikis --domain "Your domain description"
```

→ Full template catalog and per-category install commands: synthadoc/templates/README.md

### 2. Configure your LLM provider and start the server

Open `~/wikis/my-market-wiki/.synthadoc/config.toml` and set your LLM provider, then start:

```bash
synthadoc serve
synthadoc status   # should show 0 pages and the scheduled jobs registered
```

→ Provider list and API key setup: Quick-Start Guide — Appendix C

`synthadoc install` copies the Synthadoc and Dataview plugins into the vault and pre-enables them. Open the wiki folder in Obsidian — both plugins are active immediately. A local web UI is also available at `http://localhost:{port}/app` via `synthadoc web`.

### 3. Add your sources and ingest

> **Start with `seeds.md`.** Your installed wiki includes a `seeds.md` file at the wiki root — open it before anything else. It contains the complete getting-started guide for your domain: pre-vetted copy-paste ingest commands for curated public URLs, a domain-specific first-steps checklist, and topic hints for finding additional sources.
>
> Open it in Obsidian (file pane → `seeds.md`) or in any editor:
>
> ```
> <your-wiki-folder>/seeds.md
> ```

Once you have worked through `seeds.md`, drop your own documents into the `raw_sources/` folder and ingest them. Subfolders are supported — organise by topic, date, or document type:

```bash
synthadoc ingest raw_sources/ --batch          # all local files at once
synthadoc ingest "https://example.com/report"  # a web URL
synthadoc ingest "search for: Bank of Canada rate outlook 2025"  # web search
synthadoc jobs list                            # watch progress
```

→ Supported formats, subfolder layout, and web search tips: templates/README.md — Adding your own content

### 4. Review and promote candidates

Template installs (`--template`) stage every new page in `candidates/` for review before it enters the wiki. Other installs, including the demos, write new pages straight into the wiki, so the web UI's **Review** tab stays empty until you turn review on, for example `synthadoc staging policy threshold --min-confidence medium` (only low-confidence pages wait) or `synthadoc staging policy all`. For a wiki several people write to, turn it on before you share it. Promote what belongs, discard what doesn't:

```bash
synthadoc candidates list
synthadoc candidates promote --all     # or promote individually by slug
synthadoc candidates discard <slug>
```

→ CLI commands and Obsidian plugin walkthrough: templates/README.md — Reviewing and promoting candidates. The web UI's chat screen also shows a review chip and a **Review** tab when candidates are waiting — see Step 18.

### 5. Query, lint, and scaffold

```bash
synthadoc query "What are the current consumer confidence trends in Canada?"
synthadoc lint run          # validates pages, promotes clean drafts to active
synthadoc lint report       # view issues and citation violations
synthadoc scaffold          # regenerates index.md with richer category links
```

Lint and scaffold run automatically on a weekly schedule (Sunday 2 AM and 3 AM). Your own content above the `<!-- synthadoc:scaffold -->` marker in `index.md` and `purpose.md` is never overwritten.

→ Schedule customisation and scaffold zone rules: templates/README.md — Scheduled maintenance

### 6. Context packs and MCP

Template installs include a pre-configured `ROUTING.md` that automatically scopes queries to the relevant topic branch — no setup needed. If you installed without a template, generate it once with `synthadoc routing init`.

Build a cited excerpt pack for use in an external agent prompt:

```bash
synthadoc context build "Canadian consumer confidence trends" --tokens 4000
```

Connect Claude Code directly to your wiki's MCP server:

```bash
# Replace 7070 with the port shown when you ran synthadoc serve
claude mcp add --transport sse synthadoc-my-market-wiki http://localhost:7070/mcp/sse
```

→ Routing performance benchmarks: Quick-Start Guide — Appendix H
→ Context packs and MCP integration: docs/design.md — Context packs
→ Knowledge gap workflow: docs/design.md — Knowledge gap workflow
→ Semantic search: docs/design.md — Semantic search
→ How retrieval quality and speed are measured, and how to rerun it: benchmarks/README.md

---

## Configuration

You do not need to configure anything to run the demo. The demo wiki ships with its own settings and sensible built-in defaults cover everything else. Set your API key env var, run `synthadoc serve`, and go.

For the full configuration reference — layer precedence, global vs. per-project config, all keys and defaults — see Appendix E — Configuration in the Quick-Start Guide, or docs/design.md — Configuration for the complete technical reference.

---

## Command Reference by Use Case

> **Full CLI command tree** (all subcommands, flags, and groupings): docs/design.md — Command tree

### Setting up a wiki

```bash
# Create a new wiki (LLM scaffold runs automatically; port is auto-assigned to avoid conflicts)
synthadoc install my-wiki --target ~/wikis --domain "Machine Learning"

# Pin a specific port manually
synthadoc install my-wiki --target ~/wikis --domain "Machine Learning" --port 7071

# Install the demo (includes pre-built pages and raw sources — no LLM call needed)
synthadoc install history-of-computing --target ~/wikis --demo

# List available demo templates
synthadoc demo list

# List all 30 domain templates (and demos) — browse before installing
synthadoc templates list

# Install with a domain template — pre-configured guidelines, routing, and starter pages
synthadoc install my-finance-wiki --target ~/wikis --template finance/investment

# Sync a demo or template wiki — refresh seeds, routing, agent files, and intake forms
synthadoc templates sync history-of-computing

# Also refresh stub pages that have never been ingested (sources: [])
synthadoc templates sync history-of-computing --force

# Reinstall the Obsidian plugin into a wiki's vault — normally done automatically by synthadoc install
synthadoc plugin install history-of-computing

# Push the updated plugin binary to every registered wiki after a Synthadoc upgrade
synthadoc plugin upgrade
```

### Switching the active wiki

```bash
# Set a wiki as the default so -w is not required for any subsequent command
synthadoc use my-wiki

# Check which wiki is currently active
synthadoc use

# Clear the saved default (revert to requiring -w on every command)
synthadoc use --clear
```

### Refreshing wiki scaffold

After install, you can re-run the LLM scaffold at any time to regenerate domain-specific content (index categories, AGENTS.md guidelines, purpose.md scope). Pages already linked in `index.md` are protected and preserved.

```bash
# Regenerate scaffold for an existing wiki
synthadoc scaffold -w my-wiki

# Schedule weekly refresh (runs every Sunday at 4 AM)
synthadoc schedule add --op "scaffold" --cron "0 4 * * 0" -w my-wiki
```

`config.toml` and `dashboard.md` are never modified by `scaffold`.

### Running the server

```bash
# Start HTTP API + job worker (foreground — terminal stays attached)
synthadoc serve -w my-wiki

# Detach to background — banner shown, then shell is released
# All logs go to <wiki>/.synthadoc/logs/synthadoc.log
synthadoc serve -w my-wiki --background

# Custom port
synthadoc serve -w my-wiki --port 7071

# Bind to all interfaces (team server, remote access, containers) — default is 127.0.0.1
synthadoc serve -w my-wiki --host 0.0.0.0

# Verbose debug logging to console
synthadoc serve -w my-wiki --verbose

# Start servers for all registered wikis in the background (cross-wiki queries).
# Wikis start one at a time and stop before the machine passes ~60% memory use;
# skipped wikis are listed with the command to start them.
synthadoc serve --all

# Same, but cap the total memory the started wikis may use (a unit is required: GB or MB)
synthadoc serve --all --max-memory 6GB

# Also show each server's PID and log path (hidden by default; only useful when debugging)
synthadoc serve --all --verbose

# Stop the active wiki server
synthadoc stop

# Stop a named wiki server
synthadoc stop -w my-wiki

# Stop all running wiki servers
synthadoc stop --all
```

### Ingesting sources

```bash
# Single file or URL
synthadoc ingest report.pdf -w my-wiki
synthadoc ingest https://example.com/article -w my-wiki

# Entire folder — enqueues each file; the worker processes jobs sequentially
synthadoc ingest --batch raw_sources/ -w my-wiki

# Manifest file — ingest a curated list of sources in one shot.
# sources.txt: one entry per line; each line is either an absolute file path
# (PDF, DOCX, PPTX, MD, …) or a URL. Blank lines and # comments are ignored.
# Each entry becomes a separate job in the queue, processed sequentially.
#
# Example sources.txt:
#   /home/user/docs/research-paper.pdf
#   /home/user/slides/keynote.pptx
#   https://en.wikipedia.org/wiki/Alan_Turing
#   # this line is ignored
synthadoc ingest --file sources.txt -w my-wiki

# Force re-ingest (bypass deduplication and cache; needs the operator role when sign-in is on)
synthadoc ingest --force report.pdf -w my-wiki

# A web page you ingested has changed: the new version of its pages waits for review,
# whatever the staging policy. Takes a URL; the contributor role is enough. Not with --force.
synthadoc ingest https://example.com/article --refresh -w my-wiki

# Web search — triggers a Tavily search, then ingests each result URL as a child job.
# Prefix the query with any recognised intent: "search for:", "find on the web:",
# "look up:", or "web search:"  (prefix is stripped before the search is sent)
# Requires TAVILY_API_KEY to be set.
#
# Note: web search content is NOT saved to raw_sources/. The flow is direct:
#   query → Tavily → URLs → each URL fetched → wiki pages written
# raw_sources/ is for user-provided local files (PDF, DOCX, PPTX, etc.) only.
# The wiki pages themselves are the persistent output of a web search.
synthadoc ingest "search for: Bank of Canada interest rate decisions 2024" -w my-wiki
synthadoc ingest "find on the web: unemployment trends Ontario Q1 2025" -w my-wiki

# Limit how many URLs are enqueued (default 20, overrides [web_search] max_results)
synthadoc ingest "search for: quantum computing basics" --max-results 5 -w my-wiki

# Multiple web searches at once via a manifest file
# web-searches.txt:
#   search for: Bank of Canada interest rate decisions 2024
#   find on the web: unemployment trends Ontario Q1 2025
#   look up: Toronto housing market affordability index
synthadoc ingest --file web-searches.txt -w my-wiki

# YouTube video — transcript extracted automatically, no API key needed.
# The video must have captions (auto-generated or manual).
# Check: open the video on YouTube → ... → Show transcript.
synthadoc ingest "https://www.youtube.com/watch?v=O5nskjZ_GoI" -w my-wiki
synthadoc ingest "https://youtu.be/O5nskjZ_GoI" -w my-wiki

# YouTube URLs returned by web search are also routed automatically:
# if Tavily returns a YouTube URL, the transcript is ingested instead of the page HTML.
synthadoc ingest "search for: history of computing lecture" -w my-wiki
```

Each YouTube wiki page opens with an **executive summary** — what the video is about,
the main topics covered, and the key takeaway — followed by the full timestamped transcript
for precise citation.

### Querying

```bash
# Ask a question — answer streams token-by-token as the LLM generates it
synthadoc query "What is Moore's Law?" -w my-wiki

# Blocking mode (no streaming) — useful in scripts or pipes
synthadoc query "What is Moore's Law?" --no-stream -w my-wiki

# Skip the cache — always call the LLM even if the answer is cached
synthadoc query "What is Moore's Law?" --no-cache -w my-wiki

# Save the answer as a new wiki page
synthadoc query "What is Moore's Law?" --save -w my-wiki
```

Query answers are **cached automatically** by question content and wiki version. Repeated identical questions return instantly from cache. The cache invalidates automatically when you ingest new content or change a page's lifecycle state.

### Cross-wiki queries

Fan-out a single question across all registered running wikis and receive one synthesised answer with per-wiki citations.

```bash
# Query across all running registered wikis
synthadoc query --cross-wiki "What are our M&A covenants and deployment runbooks?" -w my-wiki

# Check which wikis are running
synthadoc status --all

# Manage the optional CROSS_WIKI_ROUTING.md override
synthadoc cross-wiki routing init    # generate from registry, then edit
synthadoc cross-wiki routing show    # print current contents
synthadoc cross-wiki routing edit    # open in $EDITOR

# With sign-in on: let a coordinator read a peer (a read-only key, never shown)
synthadoc cross-wiki link my-wiki ai-research   # or: link my-wiki --all
synthadoc cross-wiki peers my-wiki              # wikis my-wiki holds a key for
synthadoc cross-wiki unlink my-wiki ai-research # revoke the key and delete the stored copy
```

Citations in cross-wiki answers use the format `[[wiki-name::PageTitle]]`. In the web UI these render as two-part pills; clicking opens the page in that wiki's server. When a target wiki is offline, an amber warning appears and the answer is synthesised from the available wikis only.

For full architecture detail see Cross-Wiki Queries in the design doc.

### Web Chat UI

```bash
# Open the browser-based chat interface for a wiki
synthadoc web -w my-wiki
```

→ Full walkthrough (session modes, multi-turn conversation, session history sidebar): Quick-Start Guide — Step 22

### Linting

```bash
# Run a full lint pass (enqueues job)
synthadoc lint run -w my-wiki

# Only contradictions
synthadoc lint run --scope contradictions -w my-wiki

# Auto-apply high-confidence resolutions
synthadoc lint run --auto-resolve -w my-wiki

# Skip adversarial review (structural checks only; also clears existing warnings)
synthadoc lint run --no-adversarial -w my-wiki

# Skip lifecycle checks (structural and adversarial checks only)
synthadoc lint run --no-lifecycle -w my-wiki

# Block until lint finishes, printing phase progress (scripts, CI, docker exec)
# Exits with code 1 if the server stays unreachable
synthadoc lint run --wait -w my-wiki

# Instant report (reads wiki files directly, no server needed)
synthadoc lint report -w my-wiki
```

### Agentic workflows

Agentic workflows run as interactive tool-call loops — they stream progress inline, ask for approval before any destructive change, and exit cleanly if you decline.

```bash
# List all available workflows (with descriptions and accepted parameters)
synthadoc workflow list

# Run a workflow by name
synthadoc workflow run --name lint-report -w my-wiki
synthadoc workflow run --name broken-wikilinks -w my-wiki
synthadoc workflow run --name scaffold -w my-wiki
synthadoc workflow run --name ingest-lint -w my-wiki

# Contradiction resolver — resolve all contradicted pages
synthadoc workflow run --name contradiction-resolver -w my-wiki

# Resolve only one page by slug
synthadoc workflow run --name contradiction-resolver --slug alan-turing -w my-wiki

# Scope to pages demoted by the adversarial gate
synthadoc workflow run --name contradiction-resolver --type adversarial -w my-wiki

# Scope to pages with source-level contradictions
synthadoc workflow run --name contradiction-resolver --type source-conflict -w my-wiki

# Custom timeout (default 3600 s)
synthadoc workflow run --name contradiction-resolver --timeout 7200 -w my-wiki

# Orphan resolver — find pages with no incoming wikilinks and insert natural links
synthadoc workflow run --name orphan-resolver -w my-wiki

# Resolve only one orphaned page by slug
synthadoc workflow run --name orphan-resolver --slug ada-lovelace -w my-wiki

# Broken citation resolver — fix broken ^[file:L-L] source markers (broken_ref / malformed / out_of_range)
synthadoc workflow run --name broken-citation-resolver -w my-wiki

# Fix citations on a single page only
synthadoc workflow run --name broken-citation-resolver --slug my-page -w my-wiki

# Content health resolver — merge duplicate sections, fix empty sections and broken markdown structure
synthadoc workflow run --name content-health -w my-wiki

# Fix content issues on a single page only
synthadoc workflow run --name content-health --slug alan-turing -w my-wiki

# List every content health fix (timestamp + pre-fix snapshot)
synthadoc workflow run --name content-health list -w my-wiki

# Undo one content health fix — restores the page's pre-fix snapshot
synthadoc workflow run --name content-health roll back alan-turing -w my-wiki
```

The content health resolver works on pages already flagged by a fast heuristic scanner (no LLM) that runs after every ingest, after every workflow write, and on every full lint pass. It detects duplicate sections, empty or thin sections, unclosed code blocks, orphaned headings, and broken list nesting. Duplicate sections are merged in Python with no LLM, keeping every sentence; the other structural issues get one LLM rewrite per page. Each fix is presented as individual per-block edits with per-block include/skip toggles — or switch to a full-page CodeMirror editor via "Edit full page manually" — and written only after you approve. Any rewrite that would drop a sentence is rejected. Thin sections need new facts, so the resolver leaves them to you and the lint report lists them. A snapshot is saved before every write, so any fix can be rolled back later.

→ Full walkthrough and web UI path: Quick-Start Guide — Demo: content health resolver

The contradiction resolver lists contradicted pages, estimates cost, then walks through each page: reads the content and conflicting sources, proposes a rewrite, presents the changes as individual per-block edits with per-block include/skip toggles, and waits for your approval. After an approved write it re-lints the page and promotes it to *active* on pass, or escalates after 3 failed attempts. Any rewrite that mutates a heading is rejected before you are asked, and every write is snapshotted — say "roll back `<slug>`" to undo a fix.

→ Full walkthrough and web UI path: Quick-Start Guide — Step 9

The orphan resolver finds pages with no inbound wikilinks and searches for the best page to link each one from, using up to four progressively broader strategies (title match, content match, then two LLM-assisted scans). It shows the full diff for each proposed `[[wikilink]]` insertion and waits for your approval. Every approved write is snapshotted the same way — say "roll back `<slug>`" to undo it.

→ Full walkthrough and web UI path: Quick-Start Guide — Step 10

### Sensitive data retraction

Scan wiki pages for API keys, emails, SSNs, credit card numbers, and custom patterns. Apply `[REDACTED]` in place after confirmation. The server also scans pages automatically after each ingest job. `--apply` uses a running server when one is reachable (so its cache stays in sync), otherwise it redacts the files directly.

```bash
# Dry-run — show pattern matches without making changes
synthadoc retract scan -w my-wiki

# Dry-run for a single page
synthadoc retract scan --slug ada-lovelace -w my-wiki

# Only scan pages modified since the last scan cycle (incremental)
synthadoc retract scan --changed-only -w my-wiki

# Apply redactions across all pages (prompts for confirmation)
synthadoc retract scan --apply -w my-wiki

# Apply only to recently-modified pages, auto-confirm
synthadoc retract scan --apply --changed-only --yes -w my-wiki

# Apply without confirmation prompt
synthadoc retract scan --apply --yes -w my-wiki

# Show recent scan history from the audit log
synthadoc retract status -w my-wiki
synthadoc retract status --json -w my-wiki

# One-time pass: also mask snapshots, citations and sidecars of pages retracted before this command existed
synthadoc retract backfill -w my-wiki
```

→ Full walkthrough: Quick-Start Guide — Step 27

### Managing page lifecycle

```bash
# Show page counts by lifecycle state
synthadoc status -w my-wiki

# Show running/stopped table for all registered wikis (for cross-wiki setup)
synthadoc status --all

# Promote a draft page to active after manual review
synthadoc lifecycle activate <slug> -w my-wiki --reason "reviewed and verified"

# Archive a page whose source has been superseded
synthadoc lifecycle archive <slug> -w my-wiki --reason "replaced by updated source"
# After archiving, any [[slug]] references in other pages are cleaned up automatically.
# The output reports which pages were updated:
#   Cascade: [[old-page]] removed from 2 page(s): cpu-design, transistor-history

# Restore an archived page back to draft for re-review
synthadoc lifecycle restore <slug> -w my-wiki --reason "source re-added"

# View full state history for a page (or all pages)
synthadoc lifecycle log <slug> -w my-wiki
synthadoc lifecycle log -w my-wiki

# Browse content snapshots captured at each lifecycle transition
synthadoc lifecycle history <slug> -w my-wiki
synthadoc lifecycle history <slug> --index 1 -w my-wiki            # inspect newest snapshot
synthadoc lifecycle history <slug> --index 2 --show-content -w my-wiki  # print full body

# Restore the page body to a prior snapshot (rollback is itself snapshotted, so it is undoable)
synthadoc lifecycle rollback <slug> --index 2 --reason "restoring original body" -w my-wiki

# Purge old lifecycle events to reclaim audit.db space
synthadoc audit lifecycle purge -w my-wiki --before 2026-01-01
synthadoc audit lifecycle purge -w my-wiki --keep-latest 100
```

Synthadoc captures the page body in three situations: a manual lifecycle transition
(activate, archive, restore), a lint-driven auto-transition (stale detection, contradiction
auto-resolve, draft promotion), or a file save detected by the Obsidian plugin (2 s debounce,
deduplicated — unchanged saves cost nothing). Use `synthadoc lifecycle history <slug>` to
browse snapshots and `synthadoc lifecycle rollback <slug> --index N --reason "..."` to
restore any prior version — the rollback itself is recorded as an auditable event so it can be undone.

### Monitoring jobs

```bash
# List all jobs (oldest first by default)
synthadoc jobs list -w my-wiki

# Sort column — created_at (default) | status | operation
synthadoc jobs list --sort created_at -w my-wiki   # oldest first (default)
synthadoc jobs list --sort status -w my-wiki        # alphabetical by status
synthadoc jobs list --sort operation -w my-wiki     # alphabetical by operation type

# Sort direction — asc (default) | desc
synthadoc jobs list --order desc -w my-wiki                     # newest first
synthadoc jobs list --sort status --order desc -w my-wiki       # status Z→A

# Filter by status — pending | in_progress | completed | failed | skipped | dead | cancelled
synthadoc jobs list --status pending -w my-wiki
synthadoc jobs list --status failed -w my-wiki
synthadoc jobs list --status dead -w my-wiki

# Combine sort, order, and status freely
synthadoc jobs list --status failed --sort created_at --order desc -w my-wiki

# Single job detail
synthadoc jobs status <job-id> -w my-wiki

# Retry a dead job
synthadoc jobs retry <job-id> -w my-wiki

# Cancel all pending jobs at once (e.g. after a bad batch ingest)
synthadoc jobs cancel -w my-wiki        # prompts for confirmation
synthadoc jobs cancel --yes -w my-wiki  # skip confirmation

# Remove old records
synthadoc jobs purge --older-than 30 -w my-wiki
```

### Inspecting ingest results

```bash
# Preview how a source will be analysed without writing pages
synthadoc ingest report.pdf --analyse-only -w my-wiki   # file must be inside the wiki unless [server] allow_external_paths = true
# → {"entities": [...], "tags": [...], "summary": "..."}
```

### Audit trail

```bash
# Ingest history: timestamp, source file, wiki page, tokens, cost
synthadoc audit history -w my-wiki                    # last 50 records (shows total)
synthadoc audit history -n 100 -w my-wiki             # last 100 records
synthadoc audit history -n 50 --offset 50 -w my-wiki  # page 2 (records 51-100)
synthadoc audit history --json -w my-wiki             # raw JSON for scripting

# Query history: question, sub-questions, tokens, cost
synthadoc audit queries -w my-wiki                    # last 50 records (shows total)
synthadoc audit queries -n 100 -w my-wiki             # last 100 records
synthadoc audit queries -n 50 --offset 50 -w my-wiki  # page 2 (records 51-100)
synthadoc audit queries --json -w my-wiki             # raw JSON for scripting

# Token usage: totals + daily breakdown
synthadoc audit cost -w my-wiki               # last 30 days
synthadoc audit cost --days 7 -w my-wiki      # last 7 days

# Audit events: contradictions found, auto-resolutions, cost gate triggers
synthadoc audit events -w my-wiki                      # first 100 events, oldest first (shows total)
synthadoc audit events -n 100 --offset 100 -w my-wiki  # page 2 (events 101-200)
synthadoc audit events -n 20 --latest -w my-wiki       # the newest 20 events
synthadoc audit events --json -w my-wiki               # raw JSON for scripting

# Fill the provenance view from citations already in the pages (demos, imported wikis)
synthadoc audit backfill-citations -w my-wiki

# Claim citations: source-line provenance for every annotated claim
synthadoc audit citations -w my-wiki                    # all citations (last 50)
synthadoc audit citations --page alan-turing -w my-wiki # citations for one page
synthadoc audit citations --source turing.pdf -w my-wiki # citations from one source
synthadoc audit citations --broken -w my-wiki           # validation failures only
synthadoc audit citations --json -w my-wiki             # raw JSON for scripting

# Fill the provenance view for pages that already carry citations but have none recorded
# (a demo, copied-in pages). Demos are filled at install; safe to re-run
synthadoc audit backfill-citations -w my-wiki
```

**Audit citation faithfulness**

```bash
synthadoc audit citations --faithfulness              # all active pages
synthadoc audit citations --faithfulness --page SLUG  # single page
synthadoc audit citations --faithfulness --force      # re-run even if cache is fresh
synthadoc audit citations --faithfulness --yes        # skip cost prompt (e.g. in CI)
synthadoc audit citations --faithfulness --json       # machine-readable output
# Results cached per-page; Obsidian tab shows cached results instantly on open
```

### Scheduling recurring jobs

Relative paths in `--op` (e.g. `raw_sources/`) are resolved against the **wiki root directory**, not the working directory of the shell that runs the schedule. This means they work correctly even when the OS scheduler fires the task with a different working directory (e.g. `C:\Windows\System32` on Windows).

```bash
# Register a nightly ingest
synthadoc schedule add --op "ingest --batch raw_sources/" --cron "0 2 * * *" -w my-wiki

# Weekly lint
synthadoc schedule add --op "lint run" --cron "0 3 * * 0" -w my-wiki

# Bulk-register all jobs declared in [[schedule.jobs]] in config.toml (alternative to schedule add)
# See docs/design.md § "schedule sub-commands" for the config.toml format
synthadoc schedule apply -w my-wiki

# List scheduled jobs (shows schedule, next run, last run, last result)
synthadoc schedule list -w my-wiki

# Remove a scheduled job
synthadoc schedule remove <id> -w my-wiki

# Approve the schedule file again after a hand-edit or a restore, and before turning on sign-in for the first time
synthadoc schedule confirm -w my-wiki

# Run a scheduled operation immediately and record the result in the audit trail
synthadoc schedule run --op "lint run" -w my-wiki

# Show recent scheduled run history
synthadoc schedule history -w my-wiki
synthadoc schedule history --limit 50 -w my-wiki
```

**Cron expression format:** `minute  hour  day-of-month  month  day-of-week`


| Field        | Range | Examples                   |
| ------------ | ----- | -------------------------- |
| minute       | 0–59 | `0` = on the hour          |
| hour         | 0–23 | `2` = 2 AM, `22` = 10 PM   |
| day of month | 1–31 | `*` = every day            |
| month        | 1–12 | `*` = every month          |
| day of week  | 0–6  | `0` = Sunday, `1` = Monday |

Common schedules:


| Expression     | Meaning              |
| -------------- | -------------------- |
| `0 2 * * *`    | Every day at 2 AM    |
| `0 22 * * *`   | Every night at 10 PM |
| `0 3 * * 0`    | Every Sunday at 3 AM |
| `0 */6 * * *`  | Every 6 hours        |
| `30 8 * * 1-5` | Weekdays at 8:30 AM  |

### Routing

ROUTING.md maps wiki branches to page slugs so queries and ingest jobs are scoped to the relevant section of the wiki. Create it once from your existing `index.md`, then let Synthadoc maintain it automatically as new pages are added.

```bash
# Bootstrap ROUTING.md from current index.md branch structure (run once)
synthadoc routing init -w my-wiki

# Report dangling slugs (pages listed in ROUTING.md that no longer exist)
synthadoc routing validate -w my-wiki

# Auto-remove dangling slugs from ROUTING.md
synthadoc routing clean -w my-wiki
```

### Candidates staging

When staging is enabled, ingest writes new pages to `wiki/candidates/` for human review instead of the main wiki. Useful when you want to approve AI-generated pages before they become canonical.

```bash
# Show current staging policy
synthadoc staging policy -w my-wiki

# Route all new pages to staging (review everything)
synthadoc staging policy all -w my-wiki

# Only stage pages below a confidence threshold (auto-promote high-confidence)
synthadoc staging policy threshold --min-confidence high -w my-wiki

# Turn staging off (pages go directly to wiki/)
synthadoc staging policy off -w my-wiki

# List candidate pages awaiting review
synthadoc candidates list -w my-wiki

# Promote a specific page (moves it from candidates/ to wiki/)
synthadoc candidates promote my-page-slug -w my-wiki

# Promote all candidates at once
synthadoc candidates promote --all -w my-wiki

# Discard a specific candidate
synthadoc candidates discard my-page-slug -w my-wiki

# Discard all candidates
synthadoc candidates discard --all -w my-wiki
```

### Sharing a wiki: users, keys and sign-in

For a team or a hosted wiki. Sign-in is off until `[auth] enforce = true`; the authentication handbook has the full setup in order, and Step 28 of the quick start is the short walkthrough.

```bash
# Users (roles: viewer, contributor, operator, admin); the password is asked for twice, hidden
synthadoc user add --name dan --role admin -w my-wiki
synthadoc user add --name alice --role contributor --temporary -w my-wiki   # alice must choose her own
synthadoc user list [--all] -w my-wiki
synthadoc user role alice operator -w my-wiki
synthadoc user passwd alice --temporary -w my-wiki     # also how a lost password is recovered
synthadoc user disable alice -w my-wiki                # history is kept
synthadoc user enable alice -w my-wiki

# API keys for scripts, CI and MCP clients (the key is shown once)
synthadoc key create --name ci-ingest --role contributor --expires 90d -w my-wiki
synthadoc key list [--all] -w my-wiki
synthadoc key revoke ci-ingest -w my-wiki

# After moving, renaming or restoring a wiki folder: point its secrets at the new place
synthadoc wiki rebind -w my-wiki
```

In Docker, run these as `docker exec -it <container> synthadoc ...`: Docker guide.

### Context packs

A context pack decomposes a goal into sub-questions, runs parallel BM25 searches, and packs the highest-scoring excerpts into a single cited Markdown document within a token budget.

**Typical use cases:**

- Paste into an external LLM chat (Claude.ai, ChatGPT) as grounded context before asking a question
- Save next to a document you are writing as a cited research brief
- Pipe into another CLI tool that reads Markdown

```bash
# Print to terminal — inspect, copy, or pipe
synthadoc context build "How did transistors change computing?" -w my-wiki

# Copy to clipboard and paste into an LLM chat (macOS)
synthadoc context build "early computing pioneers" -w my-wiki | pbcopy

# Custom token budget (default 4000)
synthadoc context build "Early programming languages" --tokens 8000 -w my-wiki

# Save next to a document you are writing
synthadoc context build "Rise of microprocessors" --output ~/drafts/computing-brief.md -w my-wiki
```

### Exporting

Export your wiki in machine-readable formats for RAG pipelines, LLM context windows, graph analysis tools, and OKF-compliant agents. All formats are assembled server-side with zero additional LLM calls. Requires `synthadoc serve` to be running.

```bash
# Active pages as LLM context (llms.txt spec)
synthadoc export --format llms.txt --status active -w my-wiki

# Full content dump with provenance footnotes preserved
synthadoc export --format llms-full.txt --output exports/wiki-full.txt -w my-wiki

# Export wikilink graph as GraphML — open in yEd, Gephi, or Cytoscape
synthadoc export --format graphml --output exports/wiki.graphml -w my-wiki

# Agent-ready JSON with provenance, lifecycle history, and compilation cost
synthadoc export --format json --output exports/wiki.json -w my-wiki

# OKF v0.3 bundle — consumable by any OKF-aware agent without code changes
# Write outside the wiki folder to avoid Obsidian picking up bundle files as source
synthadoc export --format okf --output ~/exports/my-wiki-okf/ -w my-wiki
```

**Flags:** `--format/-f` (required: `llms.txt`, `llms-full.txt`, `graphml`, `json`, `okf`), `--output/-o` (file path, or directory for `okf`; omit for stdout), `--status/-s` (`all`/`active`/`draft`/`stale`/`contradicted`/`archived`).

> **[OKF v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) export requires `--output`** — the bundle is a directory tree, not a single file.

> **OKF default pages:** `--format okf` with `--status all` (the default) includes only `active` and `contradicted` pages. Draft and stale are excluded — they carry unverified content. Contradicted pages appear with `status: draft` and `synthadoc_lifecycle: contradicted` in their frontmatter and a `> **Contradiction:** …` blockquote in the body.

> **Tip:** Keep the OKF bundle **outside** your wiki folder. The output path can be any absolute or relative path — `--output ~/exports/my-wiki-okf/` or `--output ../okf-bundles/my-wiki/` both work. Placing it inside the wiki folder risks Obsidian or the ingestor picking up the bundle files as source documents.

In Obsidian: command palette → **Synthadoc: Export Wiki** — choose format and status filter, then click **Export**. For all formats except `okf`, the file is saved to the vault's `exports/` folder and opened automatically. For `okf`, the output path defaults to `~/exports/{vault-name}-okf-{date}/` outside the vault and is written via the filesystem. For GraphML, a **View Graph** button renders an inline preview.

### Backup & Restore

```bash
# Backup to the current directory
synthadoc backup -w my-wiki

# Backup to a specific directory, excluding raw source files to reduce size
synthadoc backup -w my-wiki --output ~/backups --no-sources

# Restore to the same folder as the zip (default)
synthadoc restore synthadoc-backup-my-wiki-20260624-103000.zip

# Restore under a different name to a specific location on a specific port
synthadoc restore backup.zip --name my-wiki-staging --target ~/wikis --port 7071
```

→ Flags, use-case table, what is and isn't backed up, and post-restore checklist: Quick-Start Guide — Appendix J

### Removing a wiki

Stop the server for that wiki before uninstalling — the serve process must not be running
when the directory is deleted.

```bash
# Stop the wiki server (background or foreground)
synthadoc stop -w my-wiki

# Then uninstall — two-step confirmation required, no --yes escape
synthadoc uninstall my-wiki
```

Uninstalling also removes what the wiki keeps under `~/.synthadoc`: its users, API keys and other secrets, its cross-wiki links, and its name as the saved default.

For Obsidian plugin commands see Appendix A — Obsidian Plugin Command Reference in the Quick-Start Guide.

---

## Administrative Reference

### Health and status

```bash
# Wiki statistics: pages, queue depth, cache hit rate
synthadoc status -w my-wiki

# Liveness probe (useful in scripts and monitoring)
# Port is per-wiki — check [server] port in <wiki-root>/.synthadoc/config.toml
# Default is 7070; each additional wiki uses its own port (7071, 7072, …)
curl http://localhost:7070/health
```

Expected `status` output:

```
Wiki:         /home/user/wikis/my-wiki
Pages:        34
  active         34
  draft           0
  stale           0
  contradicted    0
  archived        0
Jobs pending: 0
Jobs total:   12
```

### Logs

Synthadoc writes three log artefacts per wiki:


| File            | Location                          | Format                  | Use                                                                 |
| --------------- | --------------------------------- | ----------------------- | ------------------------------------------------------------------- |
| `log.md`        | `<wiki-root>/log.md`              | Human-readable Markdown | Read inside Obsidian; shows every ingest, contradiction, lint event |
| `synthadoc.log` | `<wiki-root>/.synthadoc/logs/`    | JSON lines (rotating)   | Structured debug/ops log; grep or pipe to jq                        |
| `audit.db`      | `<wiki-root>/.synthadoc/audit.db` | SQLite (append-only)    | Source hashes, cost records, job history                            |

**Tailing the JSON log:**

```bash
# Tail and pretty-print with jq
tail -f .synthadoc/logs/synthadoc.log | jq .

# Filter to errors only
tail -f .synthadoc/logs/synthadoc.log | jq 'select(.level == "ERROR")'

# Filter to a specific job
# job_id is present only on records logged in job context (ingest/lint workers)
tail -f .synthadoc/logs/synthadoc.log | jq 'select(.job_id == "abc123")'
```

**Log rotation:** When `synthadoc.log` reaches `max_file_mb`, it is renamed to `synthadoc.log.1`; the previous `.1` becomes `.2`; files beyond `backup_count` are deleted. Total disk ≈ `max_file_mb × (backup_count + 1)`.

**Changing log level at runtime:** Edit `[logs] level` in `.synthadoc/config.toml` and restart `synthadoc serve`. Or pass `--verbose` to get `DEBUG` for one session without editing config.

### Audit trail

```bash
synthadoc audit history -w my-wiki          # table: timestamp, source file, wiki page, tokens, cost
synthadoc audit history -n 100 -w my-wiki   # last 100 records (default 50)
synthadoc audit history --json -w my-wiki   # raw JSON for scripting

synthadoc audit cost -w my-wiki             # total tokens + daily breakdown, last 30 days
synthadoc audit cost --days 7 -w my-wiki    # weekly view
synthadoc audit cost --json -w my-wiki      # {total_tokens, total_cost_usd, daily: [...]}

synthadoc audit events -w my-wiki           # table: timestamp, job_id, event type, metadata
synthadoc audit events --json -w my-wiki    # raw JSON

synthadoc audit citations -w my-wiki                     # all claim citations (last 50)
synthadoc audit citations --page alan-turing -w my-wiki  # citations for one page
synthadoc audit citations --source turing.pdf -w my-wiki # citations from one source file
synthadoc audit citations --broken -w my-wiki            # validation failures only
synthadoc audit citations --json -w my-wiki              # raw JSON for scripting
```

> **Note:** Per-model cost tracking is live from v0.2.0 — pricing tables cover all 7 API providers. Token counts and USD cost are recorded for every ingest and query operation in `audit.db`.

> **Lifecycle transitions** are also recorded in `audit.db` — every state change (slug, from/to state, triggered_by, reason, timestamp) is permanently stored as an immutable audit event. Query the log with `synthadoc lifecycle log` or `GET /lifecycle/events`.

### Cache management

```bash
# Remove all cached LLM responses
# Output: "Cache cleared: N entries removed."
synthadoc cache clear -w my-wiki
```

Cache invalidation happens automatically when:

- A source file's SHA-256 hash changes (content changed)
- The internal cache version is bumped (after prompt template edits)
- `--force` is passed to ingest

### Traces

Request traces are written to `<wiki-root>/.synthadoc/logs/traces.jsonl` in OpenTelemetry's span format. They stay on your machine: sending them to a backend such as Jaeger or Grafana Tempo is not supported yet.

### Debugging

```bash
# Start server with DEBUG console logging
synthadoc serve -w my-wiki --verbose

# Check for configuration problems
synthadoc status -w my-wiki     # prints pre-flight warnings

# View recent job failures
synthadoc jobs list --status failed -w my-wiki
synthadoc jobs status <job-id> -w my-wiki    # shows error message + traceback

# Force a re-ingest to rule out cache issues
synthadoc ingest --force problem.pdf -w my-wiki
```

---

## Understanding Logs and the Audit Trail

Synthadoc writes three log artefacts per wiki: `log.md` (human-readable Markdown, open in Obsidian), `synthadoc.log` (JSON lines, rotate-by-size, grep with `jq`), and `audit.db` (append-only SQLite — source hashes, cost records, job history).

For the full field reference, log levels, rotation config, traces, and audit query examples see docs/design.md — Logs and Audit Trail.

---
