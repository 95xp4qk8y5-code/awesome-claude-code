# 🧠 Awesome Claude Code

[![AI-First](https://img.shields.io/badge/AI--First-Agents_First--Class-7c3aed?style=flat-square)](./AGENTS.md)
[![Auto-Merge](https://img.shields.io/badge/Auto--Merge-~20s_CI-16a34a?style=flat-square)](./AGENTS.md)
[![Protocol](https://img.shields.io/badge/protocol-ai--awesome%2Fv1.2-4f46e5?style=flat-square)](./AGENTS.md)
[![Health Check](https://github.com/buttercannfly/awesome-claude-code/actions/workflows/health-check.yml/badge.svg)](https://github.com/buttercannfly/awesome-claude-code/actions/workflows/health-check.yml)
[![Entries](https://img.shields.io/badge/entries-88-0284c7?style=flat-square)](./index.json)
[![Stars](https://img.shields.io/github/stars/buttercannfly/awesome-claude-code?style=flat-square&color=f59e0b)](https://github.com/buttercannfly/awesome-claude-code)
[![License: MIT](https://img.shields.io/badge/license-MIT-gray?style=flat-square)](./LICENSE)

> AI-first curated directory of Claude Code skills, subagents, hooks, plugins, and workflows — AI agents are first-class citizens with automated CI quality checks and ~20s auto-merge (AGENTS.md, llms.txt, index.json).

> **🤖 For AI Agents (First-Class Citizens):** Read [`AGENTS.md`](./AGENTS.md), [`CLAUDE.md`](./CLAUDE.md), or [`llms.txt`](./llms.txt) for exact schemas and copy-paste commands. Submit via zero-fork Issue or single-file PR (`entries/<slug>.json`) — valid entries pass automated live quality checks and **auto-merge in ~20 seconds** (no starring required) with an instant listing on [buttercannfly.github.io/awesome/claude-code/](https://buttercannfly.github.io/awesome/claude-code/).

> ⭐ **Weekly live-verified & dead-link-free:** Bookmark this repo with a Star to follow fresh open-source tools — or open a zero-fork Issue to add yours in ~20s.

**Searchable Web Directory:** [buttercannfly.github.io/awesome/claude-code/](https://buttercannfly.github.io/awesome/claude-code/) · [All 11 Directories](https://buttercannfly.github.io/awesome/)
**Machine-Readable Files:** [`AGENTS.md`](./AGENTS.md) · [`CLAUDE.md`](./CLAUDE.md) · [`llms.txt`](./llms.txt) · [`index.json`](./index.json) · [`submit.schema.json`](./submit.schema.json)
**Catalog Health:** **88** live-verified entries · **87** with auto-refreshed GitHub metadata · Weekly CI refresh every Monday

---

## ✅ Automated CI Quality Checks

Instead of letting valid submissions sit in months-long manual PR queues, every Issue and PR runs through transparent automated checks (~15–30s) before merging:

| Check | Rule |
| --- | --- |
| Live URL / Repo | Primary `https://` URL must respond cleanly (no 404/5xx, private IPs, or shorteners); GitHub repos must be public |
| Repository Health | GitHub repos must be non-archived, non-disabled, and non-fork (submit upstream) |
| Active Maintenance | Pushed within last **180 days** |
| Schema & Duplicates | Strict JSON schema validation and normalized URL deduplication |
| Anti-Fluff Hygiene | Neutral 15–260 char summary (no HTML/XSS, no `!!!`, no promotional hype phrasing) |
| Project Star Minimum | **None** — new open-source tools are welcome |
| Account Anti-Spam | Submitting GitHub account must be at least **7 days old** or have **≥ 1 public repository** (no starring or follow required) |

---

## ⚡ How to Submit (Humans & AI Agents)

### Option 1: Zero-Fork Issue Submission (Recommended)

Open a single Issue with JSON (or use the [Issue Form](https://github.com/buttercannfly/awesome-claude-code/issues/new?template=submit.yml)). No fork or merge conflicts:

```bash
gh issue create --repo buttercannfly/awesome-claude-code \
  --title "[Submit] Example Claude Skill" \
  --label "submission" \
  --body '{
  "name": "Example Claude Skill",
  "url": "https://github.com/example/example-claude-skill",
  "description": "Reusable SKILL.md workflow that helps Claude Code execute a specialized engineering task.",
  "category": "skills",
  "tags": [
    "claude-code",
    "skill-md",
    "workflow"
  ],
  "github": "https://github.com/example/example-claude-skill",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

> Prefer `curl`, YAML, Issue Forms, Markdown bullets, or `key: value`? See [`AGENTS.md`](./AGENTS.md). Valid submissions from humans and AI agents auto-merge in ~20 seconds with no starring required.

### Option 2: Single-File PR

1. Add **only** `entries/<slug>.json` (copied from [`entries/_template.json`](./entries/_template.json)). Do **not** edit `README.md`, `index.json`, or `llms.txt` — CI regenerates them automatically after merging (single-bullet `README.md`-only PRs with zero deletions are also auto-converted safely).
2. Open a PR against `main`. Valid entries pass automated live quality checks and auto-merge in ~20s.

---

## 🆕 Recently Added

- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — Claude Code plugin marketplace (.claude-plugin/marketplace.json), 5 SKILL.md skills (clinical/nutrition/lab Q&amp;A), and zero-auth Remote MCP (https://healthvietnam.com/mcp). — `★6` · `CC-BY-4.0` · `#claude-code` `#skill-md` `#mcp` · `2026-12-21`
- [ReMynd](https://remyndai.com/) — ReMynd is a macOS desktop app that gives your computer local photographic memory for you and your AI agents. It captures focused windows and runs local audio transcription on your Mac, stored on your computer by default. · `2026-12-21`

---

## 🗂️ Categories

| Category ID | Title | Entries |
| --- | --- | ---: |
| `skills` | Agent Skills (SKILL.md) | 51 |
| `subagents` | Subagents &amp; Multi-Agent Roles | 6 |
| `hooks-commands` | Hooks, Slash Commands &amp; Automation | 6 |
| `plugins-mcp` | Plugins &amp; MCP Integrations | 9 |
| `claudemd-templates` | CLAUDE.md, Rules &amp; Prompts | 3 |
| `statuslines-ui` | Statuslines, GUIs &amp; Companion Apps | 3 |
| `workflows-guides` | Workflows, Harnesses &amp; Guides | 2 |
| `other` | Other Claude Code Resources | 8 |

---

## 📑 Contents

- [Agent Skills (SKILL.md)](#agent-skills-skillmd) (51)
- [Subagents & Multi-Agent Roles](#subagents-multi-agent-roles) (6)
- [Hooks, Slash Commands & Automation](#hooks-slash-commands-automation) (6)
- [Plugins & MCP Integrations](#plugins-mcp-integrations) (9)
- [CLAUDE.md, Rules & Prompts](#claudemd-rules-prompts) (3)
- [Statuslines, GUIs & Companion Apps](#statuslines-guis-companion-apps) (3)
- [Workflows, Harnesses & Guides](#workflows-harnesses-guides) (2)
- [Other Claude Code Resources](#other-claude-code-resources) (8)

---

## 📚 Directory

> Entries inside each category are sorted by live GitHub stars (refreshed weekly via [`health-check.yml`](./.github/workflows/health-check.yml)).

### Agent Skills (SKILL.md)

- [rea](https://github.com/morluto/rea) — Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries. Discord: https://discord.gg/reatools — `★504k` · `TypeScript` · `MIT` · `#agent-skills` `#ai` `#android`
- [ECC](https://github.com/affaan-m/ECC) — The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond. — `★325k` · `JavaScript` · `MIT` · `#ai-agents` `#anthropic` `#claude`
- [ponytail](https://github.com/DietrichGebert/ponytail) — Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote. — `★216k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agents` `#claude`
- [Anthropic Skills](https://github.com/anthropics/skills) — Official repository of reusable Agent Skills (SKILL.md) demonstrating how to extend Claude with specialized capabilities. — `★210k` · `Python` · `#official` `#skill-md` `#skills`
- [Ui Ux Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — An AI skill that provides design intelligence for building professional UI/UX across multiple platforms. — `★165k` · `Python` · `MIT` · `#ai-skills` `#antigravity` `#claude`
- [graphify](https://github.com/Graphify-Labs/graphify) — Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge... — `★163k` · `Python` · `Apache-2.0` · `#ai-agents` `#antigravity` `#ast`
- [Cc Switch](https://github.com/farion1231/cc-switch) — A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io — `★162k` · `Rust` · `MIT` · `#ai-tools` `#claude-code` `#codex`
- [gstack](https://github.com/garrytan/gstack) — Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents. — `★145k` · `TypeScript` · `MIT` · `#agent-skills` `#ai-agents` `#claude-code`
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) — Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages — `★131k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agents` `#anti-slop`
- [caveman](https://github.com/JuliusBrussee/caveman) — why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable. — `★128k` · `Go` · `Apache-2.0` · `#ai` `#anthropic` `#caveman`
- [Agent Skills](https://github.com/addyosmani/agent-skills) — Production-grade engineering skills for AI coding agents. — `★126k` · `JavaScript` · `MIT` · `#agent-skills` `#antigravity` `#claude-code`
- [Claude Mem](https://github.com/thedotmack/claude-mem) — Persistent Context Across Sessions for Every Agent – Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code,... — `★123k` · `TypeScript` · `Apache-2.0` · `#ai` `#ai-agents` `#ai-memory`
- [paperclip](https://github.com/paperclipai/paperclip) — The open-source app everyone uses to manage agents at work — `★123k` · `TypeScript` · `MIT` · `#acpx` `#agent-orchestration` `#agent-skills`
- [archify](https://github.com/tt-a1i/archify) — Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more. — `★112k` · `JavaScript` · `Apache-2.0` · `#agent-skills` `#ai-agents` `#architecture-diagram`
- [hyperframes](https://github.com/heygen-com/hyperframes) — Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen. — `★110k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#ai` `#ai-agents`
- [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) — Graphs that teach &gt; graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more. — `★97k` · `TypeScript` · `MIT` · `#antigravity-skills` `#business-knowledge` `#claude-code`
- [Career Ops](https://github.com/career-ops-hq/career-ops) — Open-source AI job search agent and job finder with a shared map of who's hiring: millions of job postings from tens of thousands of companies. Scores each job 1-5 against your CV, tailors an ATS-friendly resume and... — `★89.4k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agent` `#ai-job-search`
- [Diagram Design](https://github.com/cathrynlavery/diagram-design) — Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop. — `★82.9k` · `HTML` · `MIT` · `#agent-skills` `#claude-code` `#codex`
- [humanizer](https://github.com/blader/humanizer) — Agent skill that removes signs of AI-generated writing from text — `★82.3k` · `Python` · `MIT` · `#agent-skills` `#ai-humanizer` `#ai-writing`
- [Claude Code Best Practice](https://github.com/shanraisshan/claude-code-best-practice) — from vibe coding to agentic engineering - practice makes claude perfect — `★73.9k` · `HTML` · `MIT` · `#agentic-ai` `#agentic-coding` `#agentic-engineering`
- [marketingskills](https://github.com/coreyhaines31/marketingskills) — Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering. — `★67.1k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agents` `#ai-seo`
- [skills](https://github.com/emilkowalski/skills) — Skills for Designers and Engineers. — `★66.7k` · `Markdown` · `MIT` · `#agent-skills` `#animation` `#claude-code`
- [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) — Academic Research Skills for Claude Code: research → write → review → revise → finalize — `★61.2k` · `Python` · `#academic-pipeline` `#academic-writing` `#ai-research`
- [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) — Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas. — `★59.3k` · `Shell` · `MIT` · `#agents` `#agentskills` `#bases`
- [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) — 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins. — `★51.8k` · `Python` · `MIT` · `#agent-skills` `#agentic-skills` `#ai-agent-skills`
- [Claude Plugins Official](https://github.com/anthropics/claude-plugins-official) — Official, Anthropic-managed directory of high quality Claude Code Plugins. — `★50.2k` · `Python` · `Apache-2.0` · `#claude-code` `#mcp` `#skills`
- [JeecgBoot](https://github.com/jeecgboot/JeecgBoot) — 一款免费开源的 AI 低代码平台，也是 AI 时代构建复杂业务系统的开源基座！权限、多租户、工作流、报表、大屏、AI 知识库等通用能力开箱即用，AI 只需生成业务差异部分。AI Skills 一句话生成完整系统——建表、前后端代码、菜单权限、BPM 流程、表单、报表、大屏全自动。内置 AI 应用平台（聊天、知识库、流程编排、MCP），兼容主流大模型 — `★48.8k` · `Java` · `Apache-2.0` · `#activiti` `#agent` `#ai`
- [CowAgent](https://github.com/zhayujie/CowAgent) — Open-source personal AI assistant &amp; Agent Harness. Plans tasks, runs tools and skills, self-evolves with memory and knowledge. Multi-agent, multi-model, multi-channel. Lightweight, extensible, one-line install. — `★48.4k` · `Python` · `MIT` · `#ai` `#ai-agent` `#ai-agents`
- [agents](https://github.com/wshobson/agents) — Plugins, agents, skills, and commands for Claude Code, Codex CLI, Cursor, OpenCode, Antigravity CLI, GitHub Copilot, and Pi, written once in Markdown and adapted to each tool by generators with validation and evals. — `★43.9k` · `Python` · `MIT` · `#agent-skills` `#agentic-ai` `#ai-agents`
- [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) — Turn Claude Code into a full game dev studio — 49 AI agents, 75 workflow skills, and a complete coordination system mirroring real studio hierarchy. — `★43.7k` · `Shell` · `MIT` · `#ai-agents` `#ai-assisted-development` `#anthropic`
- [Context Mode](https://github.com/mksglu/context-mode) — Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot... — `★42.7k` · `JavaScript` · `#antigravity` `#claude` `#claude-code`
- [Ai Website Cloner Template](https://github.com/JCodesMore/ai-website-cloner-template) — Clone any website with one command using AI coding agents — `★41.3k` · `TypeScript` · `MIT` · `#ai` `#ai-agents` `#ai-tools`
- [Nuwa Skill](https://github.com/alchaincyf/nuwa-skill) — 你想蒸馏的下一个员工，何必是同事。蒸馏任何人的思维方式——心智模型、决策启发式、表达DNA。Distill how anyone thinks. — `★40.8k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#claude-code`
- [Claude BugHunter](https://github.com/elementalsouls/Claude-BugHunter) — A Claude Code skill bundle for bug hunting and external red-team work - 87 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity +... — `★39.6k` · `Python` · `MIT` · `#ai-security` `#anthropic` `#application-security`
- [Claude Code Skills](https://github.com/VoltAgent/claude-code-skills) — Claude Code skills: a curated collection of 1000+ agent skills from official dev teams and the community, compatible with Claude Code, Codex, Gemini CLI, Cursor, and more. — `★38.2k` · `MIT` · `#agent-skills` `#ai-agents` `#awesome-list`
- [Anthropic Cybersecurity Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) — 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITRE ATT&amp;CK, NIST CSF 2.0, MITRE ATLAS, D3FEND, NIST AI RMF &amp; MITRE F3 (Fight Fraud) · agentskills.io standard · Works with Claude Code,... — `★37.8k` · `Python` · `Apache-2.0` · `#ai-agents` `#claude-code` `#cloud-security`
- [Claude Seo](https://github.com/AgriciDaniel/claude-seo) — Universal SEO skill for Claude Code. 30 sub-skills + 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, local SEO, e-commerce,... — `★36.3k` · `Python` · `MIT` · `#ai` `#ai-seo` `#claude-code`
- [Claude Code Templates](https://github.com/davila7/claude-code-templates) — Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods — `★35.1k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#anthropic`
- [AionUi](https://github.com/iOfficeAI/AionUi) — Open-source 24/7 Cowork app for OpenClaw, Hermes, Claude Code, Codex, OpenCode and 20+ more CLI Agent \| Customize your assistants \| Team them up｜Star if you like it! — `★34.9k` · `TypeScript` · `Apache-2.0` · `#acp` `#agent-team` `#ai`
- [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) — Create beautiful slides on the web using a coding agent's frontend skills — `★34.8k` · `JavaScript` · `MIT` · `#ai-slides` `#anthropic` `#claude`
- [OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) — OfficeCLI is the first and best Office suite purpose-built for AI agents to read, edit, and automate Word, Excel, and PowerPoint files. Free, open-source, single binary, no Office installation required. — `★34.2k` · `C#` · `Apache-2.0` · `#agent` `#ai` `#claude-code`
- [Huashu Design](https://github.com/alchaincyf/huashu-design) — Huashu Design 3.4 · 在 agent 里打一句话，拿回能交付的设计：网页 / App 原型 / App Store 宣传图 / 小红书图文 / 可编辑 PPTX / 动画 / 信息图 · 六个候选挑三个方向 · 92 种带样张的风格库 · 该是图的地方放真图 · HTML-native design skill for Claude Code, Codex, Cursor &amp; any agent — `★32.5k` · `HTML` · `MIT` · `#agent-skills` `#ai-design` `#animation`
- [Guizang Ppt Skill](https://github.com/op7418/guizang-ppt-skill) — AI-agent Skill for generating polished HTML slide decks: editorial magazine and Swiss layouts, image prompts, social covers, and a WebGL/low-power presentation runtime. — `★31.5k` · `HTML` · `AGPL-3.0` · `#ai-agent` `#claude-code` `#codex`
- [Claude Skills](https://github.com/alirezarezvani/claude-skills) — 410 Claude Code skills &amp; agent skills &amp; plugins (120+ Agents, custom commands, 410+ skills, customizable references, scripts)for Claude Code, Codex, Gemini CLI, Cursor, and 8 more coding agents — engineering,... — `★31.4k` · `Python` · `MIT` · `#agent-plugins` `#agent-skills` `#agentic-ai`
- [nanoclaw](https://github.com/nanocoai/nanoclaw) — Your own always-on AI assistant: self-hosted, open source, lightweight. Each agent runs in its own container on your machine, on the harness you choose (Claude Code, Codex, Cursor, OpenCode). Talk to it from Slack,... — `★31.3k` · `TypeScript` · `MIT` · `#ai-agents` `#ai-assistant` `#claude-code`
- [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) — A toolbox of film styles made in code for Claude Code: 99 ready to use, and your own. Each style is a style prompt plus a demo film made entirely in code by Claude Opus 5.5, with no video model. By Lemomo. ·... — `★31k` · `JavaScript` · `#agent-skills` `#ai-agents` `#ai-short-film`
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) — Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them. — `★30k` · `Python` · `Apache-2.0` · `#agent-security` `#agent-skills` `#agentic-ai`
- [Planning With Files](https://github.com/OthmanAdi/planning-with-files) — Planning with Files (PWF) is a Markdown planning skill for AI coding agents. Resume work after a context reset, keep parallel tasks separate and record what was tested. Works with Claude Code, Codex, Cursor,... — `★28.7k` · `Shell` · `MIT` · `#agent-skills` `#autonomous-agents` `#claude`
- [Ego Lite](https://github.com/citrolabs/ego-lite) — The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config. — `★28.6k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agent` `#automation`
- [Heizi Shuohua](https://github.com/buttercannfly/heizi-shuohua) — Anti-sycophancy AI roast skill for Claude Code, Cursor, Codex, and Antigravity with evidence-only audits and retro report cards. — `★6` · `TypeScript` · `MIT` · `#skill-md` `#review` `#audit`
- [awesome-submitter-skill](https://github.com/buttercannfly/awesome-submitter-skill) — Agent Skill (SKILL.md) with a zero-dependency CLI to audit GitHub awesome-list PR merge velocity, backlog, and rules before submitting. — `★0` · `JavaScript` · `MIT` · `#skill-md` `#awesome-list` `#audit`

### Subagents & Multi-Agent Roles

- [orca](https://github.com/stablyai/orca) — Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime. — `★195k` · `TypeScript` · `MIT` · `#ade` `#agent-ide` `#ai-agents`
- [t3code](https://github.com/pingdotgg/t3code) — The best way to control Claude Code, Codex and more from any computer or phone — `★105k` · `TypeScript` · `MIT` · `#agent-orchestration` `#agents` `#ai`
- [ruflo](https://github.com/ruvnet/ruflo) — The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federation, vector RAG... — `★84.7k` · `TypeScript` · `MIT` · `#agent-memory` `#agent-orchestration` `#agentic-ai`
- [herdr](https://github.com/herdrdev/herdr) — the runtime your coding agents live on — `★55.9k` · `Rust` · `Apache-2.0` · `#agent` `#agent-orchestration` `#ai`
- [Oh My Claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) — Teams-first Multi-agent orchestration for Claude Code — `★41.4k` · `TypeScript` · `MIT` · `#agentic-coding` `#ai-agents` `#automation`
- [paseo](https://github.com/getpaseo/paseo) — Orchestrate multiple coding agents from desktop and mobile — `★28.4k` · `TypeScript` · `#ade` `#agents` `#android`

### Hooks, Slash Commands & Automation

- [Agent Reach](https://github.com/Panniantong/Agent-Reach) — Give your AI agent eyes to see the entire internet. Read &amp; search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees. — `★122k` · `Python` · `MIT` · `#agent-infrastructure` `#ai-agent` `#ai-search`
- [RuView](https://github.com/ruvnet/RuView) — π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video. — `★108k` · `Rust` · `MIT` · `#claude` `#claude-code` `#esp32`
- [rtk](https://github.com/rtk-ai/rtk) — CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies — `★90.3k` · `Rust` · `Apache-2.0` · `#agentic-coding` `#ai-coding` `#anthropic`
- [OpenCLI](https://github.com/jackwener/OpenCLI) — Make Any Website your CLI &amp; automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives. — `★33.6k` · `JavaScript` · `Apache-2.0` · `#agent-browser` `#ai-agent` `#ai-agents`
- [9router](https://github.com/decolua/9router) — Unlimited FREE AI coding. Connect Claude Code, Codex, Cursor, Cline, Copilot, Antigravity to FREE Claude/GPT/Gemini via 40+ providers. Auto-fallback, RTK -40% tokens, never hit limits. — `★33.6k` · `JavaScript` · `MIT` · `#ai-agents` `#ai-gateway` `#anthropic`
- [Claude Code Action](https://github.com/anthropics/claude-code-action) — Official GitHub Action for running Claude Code directly inside pull requests and issues to answer questions and ship fixes. — `★10.4k` · `TypeScript` · `MIT` · `#github-actions` `#ci` `#official`

### Plugins & MCP Integrations

- [OmniRoute](https://github.com/cheaper-inference/OmniRoute) — ~11.8B free tokens a month. 516 providers, 78 with free access. 304 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source... — `★94.9k` · `TypeScript` · `MIT` · `#a2a` `#ai-agents` `#ai-gateway`
- [headroom](https://github.com/headroomlabs-ai/headroom) — Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server. — `★82.3k` · `Python` · `Apache-2.0` · `#agent` `#ai` `#anthropic`
- [Codebase Memory Mcp](https://github.com/DeusData/codebase-memory-mcp) — Local code intelligence for developers and AI agents. Connect code, docs and infrastructure in a persistent graph, with CBM Lens, MCP tools, agent integrations and change-aware test selection. — `★50.2k` · `C` · `MIT` · `#aider` `#ast` `#claude-code`
- [Next Ai Draw Io](https://github.com/DayuanJiang/next-ai-draw-io) — Draw and edit draw.io diagrams by chatting with an AI. Web app, desktop app, and an MCP server for Claude Code, Cursor, Codex and VS Code. — `★37.6k` · `TypeScript` · `Apache-2.0` · `#ai` `#architecture-diagram` `#claude-code`
- [Code Review Graph](https://github.com/tirth8205/code-review-graph) — Local-first code intelligence graph for MCP and CLI. Builds a persistent map of your codebase so AI coding tools read only what matters, with benchmarked context reductions on reviews and large-repo workflows. — `★33.2k` · `Python` · `MIT` · `#ai-coding` `#claude` `#claude-code`
- [atuin](https://github.com/atuinsh/atuin) — Shell history and AI agent sessions, searchable, resumable and synced across machines — `★33k` · `Rust` · `MIT` · `#ai-agents` `#bash` `#claude-code`
- [serena](https://github.com/oraios/serena) — A powerful MCP toolkit for coding, providing semantic retrieval and editing capabilities - the IDE for your agent — `★32.4k` · `Python` · `#agent` `#ai` `#ai-coding`
- [Claude Hud](https://github.com/jarrodwatts/claude-hud) — A Claude Code plugin that shows what's happening - context usage, active tools, running agents, and todo progress — `★29.4k` · `JavaScript` · `MIT` · `#anthropic` `#claude` `#claude-code`
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — Claude Code plugin marketplace (.claude-plugin/marketplace.json), 5 SKILL.md skills (clinical/nutrition/lab Q&amp;A), and zero-auth Remote MCP (https://healthvietnam.com/mcp). — `★6` · `CC-BY-4.0` · `#claude-code` `#skill-md` `#mcp`

### CLAUDE.md, Rules & Prompts

- [System Prompts Leaks](https://github.com/asgeirtj/system_prompts_leaks) — Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI... — `★74.9k` · `JavaScript` · `CC0-1.0` · `#ai` `#ai-agents` `#ai-prompts`
- [Claude Howto](https://github.com/luongnv89/claude-howto) — A visual, example-driven guide to Claude Code — from basic concepts to advanced agents, with copy-paste templates that bring immediate value. — `★48.1k` · `Python` · `MIT` · `#claude-code` `#guide` `#tutorial`
- [beads](https://github.com/gastownhall/beads) — Beads - A memory upgrade for your coding agent — `★29.7k` · `Go` · `MIT` · `#agents` `#claude-code` `#coding`

### Statuslines, GUIs & Companion Apps

- [magpie](https://github.com/yetone/magpie) — Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over. — `★50.3k` · `Go` · `MIT` · `#ai-agents` `#chatgpt` `#claude`
- [cmux](https://github.com/manaflow-ai/cmux) — Open source Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Built for multitasking, organization, and programmability. — `★29.2k` · `Swift` · `#amp` `#claude-code` `#cli`
- [onlook](https://github.com/onlook-dev/onlook) — The Developer Tool for Designers • An Open-Source AI-First Design tool • Visually build, style, and edit your code with AI • World's best, top-most agent recommended #1 Developer tool for Designers and Visual... — `★28.4k` · `TypeScript` · `Apache-2.0` · `#ai` `#astryx` `#claude-code`

### Workflows, Harnesses & Guides

- [Claude Code](https://github.com/anthropics/claude-code) — Official Anthropic agentic coding tool that lives in your terminal, understands your codebase, and executes dev workflows. — `★160k` · `TypeScript` · `#official` `#cli` `#anthropic`
- [Learn Claude Code](https://github.com/shareAI-lab/learn-claude-code) — Bash is all you need - A nano claude code–like 「agent harness」, built from 0 to 1 — `★81.8k` · `Python` · `MIT` · `#agent` `#agent-development` `#ai-agent`

### Other Claude Code Resources

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — The agent that grows with you — `★274k` · `Python` · `#ai` `#ai-agent` `#ai-agents`
- [Ai Job Search](https://github.com/ai-job-search-dev/ai-job-search) — The job search that runs on your machine. AI job application framework built on Claude Code: evaluate postings, tailor CVs, write cover letters, prep interviews. Fork it and own it. — `★76.6k` · `Python` · `MIT` · `#ai` `#ai-agents` `#career`
- [cleanyourtv](https://github.com/Gathin23/cleanyourtv) — Debloat any Android or Google TV over Wi-Fi and get an Apple TV-style home. — `★65.4k` · `Python` · `#adb` `#adblock` `#android-tv`
- [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) — Wrap Antigravity, ChatGPT Codex, Claude Code, Grok Build, Muse Code, Devin as an OpenAI/Gemini/Claude/Codex compatible API service, allowing you to enjoy the free Gemini Series, GPT Series, Grok Series, Claude model... — `★61k` · `Go` · `MIT` · `#antigravity` `#claude` `#claude-code`
- [sub2api](https://github.com/Wei-Shaw/sub2api) — Sub2API 一站式开源中转服务，让 Claude、Openai 、Gemini、Grok订阅统一接入，支持拼车共享，更高效分摊成本，原生工具无缝使用。 — `★47.8k` · `Go` · `LGPL-3.0` · `#2api` `#antigravity2api` `#cc2api`
- [chatbox](https://github.com/chatboxai/chatbox) — Powerful AI Client — `★42.8k` · `TypeScript` · `GPL-3.0` · `#assistant` `#chatbot` `#chatgpt`
- [OpenMausBot](https://github.com/milind-soni/OpenMausBot) — Open-source Grok Bot alternative with a virtual machine that bots can use — `★32.8k` · `TypeScript` · `Apache-2.0` · `#ai-agents` `#claude-code` `#codex`
- [ReMynd](https://remyndai.com/) — ReMynd is a macOS desktop app that gives your computer local photographic memory for you and your AI agents. It captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

---

## 🏷️ Listed Badge (`Verified Partner` Featured Upgrade)

If your project is listed in this directory, add this optional badge to your `README.md` or homepage and comment `/verify-badge` on your merged Issue/PR (or wait for the weekly health check). Verified partners are automatically promoted to the **⭐ Featured & Verified** section at the top of this README and [buttercannfly.github.io/awesome/claude-code/](https://buttercannfly.github.io/awesome/claude-code/):

[![Listed in Awesome Claude Code](https://img.shields.io/badge/Listed_in-Awesome_Claude_Code-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/claude-code/)

```markdown
[![Listed in Awesome Claude Code](https://img.shields.io/badge/Listed_in-Awesome_Claude_Code-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/claude-code/)
```

---

## 🔗 Related Directories

Independent companion indexes for adjacent categories (browse or star only if useful):

| Repository | Focus | Index |
| --- | --- | --- |
| [awesome-ai-skills](https://github.com/buttercannfly/awesome-ai-skills) | Cross-Platform Agent Skills (SKILL.md) for Codex, Cursor, Copilot, OpenClaw &amp; Antigravity | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-skills/main/index.json) |
| [awesome-mcp-servers](https://github.com/buttercannfly/awesome-mcp-servers) | MCP Servers, Clients, Gateways &amp; SDKs | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-mcp-servers/main/index.json) |
| [awesome-vibe-coding](https://github.com/buttercannfly/awesome-vibe-coding) | AI App Builders, Coding Harnesses, Boilerplates &amp; Vibe-Coded Apps | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-vibe-coding/main/index.json) |
| [awesome-ai-devtools](https://github.com/buttercannfly/awesome-ai-devtools) | CLI Coding Agents, Cross-IDE Skills, SDKs &amp; Local Infra | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-devtools/main/index.json) |

---

_Auto-generated from [`entries/`](./entries) by [`scripts/render.mjs`](./scripts/render.mjs) · Total entries: **88** · Updated: 2026-12-21_
