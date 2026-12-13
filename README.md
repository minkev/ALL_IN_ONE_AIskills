# ALL_IN_ONE_AIskills

A comprehensive collection of 21 AI agent skill repositories, gathered in one place for easy access and reference. Repositories are **grouped by industry** and **sorted by GitHub stars (descending)** within each group.

---

## Repository Overview

### 🤖 Agent OS & Development Methodology

| # | Repository | Stars | Primary Focus | Key Features |
|---|------------|-------|---------------|------------|
| 1 | [Matt Pocock Skills](skills) | ⭐ 346,171 | Engineering skills | 30+ small composable skills: engineering, productivity, misc categories |
| 2 | [Superpowers](superpowers) | ⭐ 337,170 | Development methodology | Composable skills, subagent-driven development, TDD, plan presentation |
| 3 | [ECC](ECC) | ⭐ 322,248 | Agent harness operating system | 328+ skills, 99 commands, supports Shell/TypeScript/Python/Go/Java/Perl/Markdown |
| 4 | [Ponytail](ponytail) | ⭐ 211,540 | Lazy senior dev agent | -53% code, -41% time, -26% cost, -45% tokens; works with 20+ agents |
| 5 | [Addyosmani Agent Skills](addyosmani-agent-skills) | ⭐ 124,494 | Agent skills collection | Curated set of agent skills and utilities for coding agents |

### ⚡ Token & Model Efficiency

| # | Repository | Stars | Primary Focus | Key Features |
|---|------------|-------|---------------|------------|
| 6 | [Caveman](caveman) | ⭐ 126,516 | Token reduction & compression | 42.9% cheaper sessions; Engine/proxy/MCP/shrink Go runtime; Apache 2.0 |
| 7 | [Heretic](heretic) | ⭐ 46,986 | Training-free LLM modification | Remove censorship, suppress slop, reduce sycophancy; on your gaming PC |

### 🎨 Design & UI/UX

| # | Repository | Stars | Primary Focus | Key Features |
|---|------------|-------|---------------|------------|
| 8 | [UI/UX Pro Max](ui-ux-pro-max-skill) | ⭐ 163,236 | UI/UX design system | 80 UI styles, 194 color palettes, 74 font pairings, 141 UX guidelines, 25 chart types |
| 9 | [Diagram Design](diagram-design) | ⭐ 81,864 | Diagram as HTML+SVG | 54 diagram types, brand-matching, imports draw.io/Mermaid/Excalidraw/PlantUML |
| 10 | [Hallmark](hallmark) | ⭐ 69,940 | Design skill anti-AI-looking | 50 themes, Floor/Reflex/Finish checks, real photographs, browser linting |
| 11 | [Astryx](astryx) | ⭐ 36,162 | Open-source design system | 150+ accessible React 19 components, StyleX styling, theme-neutral, built for people and AI agents |
| 12 | [Unslop](unslop) | ⭐ 29,742 | AI UI cleanup | Removes purple gradients, glows, emoji labels, shouty code, uneven spacing |
| 13 | [Hairline](hairline) | ⭐ 4,877 | Interactive isometric figures | 33 figures for React/DOM, pointer-responsive, zero dependencies, ESM only |
| 14 | [Claude Skill](claude-skill) | ⭐ 3,163 | Award-level landing page builder | 16 MotionSites designs, 76 hero videos, 55+ technique recipes, works with Claude Code and Claude.ai |

### 🎬 Video & Media Production

| # | Repository | Stars | Primary Focus | Key Features |
|---|------------|-------|---------------|------------|
| 15 | [HyperFrames](hyperframes) | ⭐ 101,631 | AI video editor | Write HTML, render MP4; built for agents; Studio app, CLI, MCP connector; Apache 2.0 |
| 16 | [OpenMontage](OpenMontage) | ⭐ 87,359 | Agentic video production | First open-source agentic video studio; research→script→assets→edit→render; AGPLv3 |
| 17 | [Chatterbox](chatterbox) | ⭐ 28,728 | Open-source TTS models | Multilingual V3 (23+ languages), Turbo (low-latency), Nano (on-device CPU); MIT |

### 🧠 Knowledge & Documentation

| # | Repository | Stars | Primary Focus | Key Features |
|---|------------|-------|---------------|------------|
| 18 | [Understand Anything](Understand-Anything) | ⭐ 96,318 | Knowledge graph | Turns codebase/docs into interactive graph; works Claude Code/Codex/Copilot/Gemini/OpenCode |
| 19 | [Obsidian Skills](obsidian-skills) | ⭐ 58,525 | Obsidian vault skills | 14+ skills: obsidian-cli, defuddle, json-canvas, knap, and more |

### 🔒 Security & Browser

| # | Repository | Stars | Primary Focus | Key Features |
|---|------------|-------|---------------|------------|
| 20 | [Security Audit Skill](security-audit-skill) | ⭐ 86,798 | Security auditing | 6-phase audit: recon, hunting, validation, structured output, independent verification, reporting |
| 21 | [Chrome DevTools MCP](chrome-devtools-mcp) | ⭐ 63,554 | Browser control | Control/inspect live Chrome; performance insights, network analysis, screenshots, console source-mapped stack traces |

---

## Detailed Descriptions

### 🤖 Agent OS & Development Methodology

### 1. Matt Pocock Skills (mattpocock/skills)
**"Skills for real engineers" - small, composable, adaptable skills.**

- **30+ skills** organized into categories:
  - **Engineering:** ask-matt, codebase-design, code-review, diagnosing-bugs, domain-modeling, implement, implement-spec, improve-codebase-architecture, pr, prototype, research, retro, tdd, to-spec, to-tickets, triage, wayfinder, wizard
  - **Productivity:** grilling, grill-me, handoff, README.md, teach, to-questionnaire, wait-what, writing-for-agents
  - **Misc:** git-guardrails-claude-code, migrate-to-shoehorn, scaffold-exercises, setup-pre-commit
- **Newsletter:** ~60,000 devs subscribe for updates
- **Plugin installation:** `claude plugin install mattpocock-skills@claude-plugins-official`
- **GitHub Copilot:** `copilot plugin marketplace add mattpocock/skills`
- **Philosophy:** "Developing real applications is hard. Approaches like GSD, BMAD, and Spec-Kit try to help by owning the process. But while doing so, they take away your control and make bugs in the process hard to resolve."
- Skills are designed to be "small, easy to adapt, and composable. They work with any model."

### 2. Superpowers (obra/superpowers)
**Complete software development methodology for coding agents.**

- **Composable skills** that can be mixed and matched
- **Basic workflow:** Ask what you're trying to do → show design in digestible chunks → sign off → implementation plan → subagent-driven development
- **Emphasizes:** true red/green TDD, YAGNI, DRY principles
- **Subagent-driven development:** agents work through each engineering task, inspecting and reviewing their own work
- Can work autonomously for hours at a time
- Commercial support available at sales@primeradiant.com
- Installation varies by harness (Claude Code, Antigravity, Codex, Cursor, Devin, Factory Droid, Gemini CLI, GitHub Copilot, Grok Build, Kimi Code, OpenCode, Pi, Qwen Code, Hermes Agent, Muse)

### 3. ECC (affaan-m/ECC)
**The agent harness operating system.** ECC is a comprehensive platform that provides the foundation for building and running AI coding agents. It includes:

- **328+ skills** covering everything from accessibility, architecture audits, agent payment (x402), to various backend patterns and frameworks
- **99 commands** for common development tasks (build-fix, code-review, cost-report, flutter-test, go-test, etc.)
- Multi-language support: Shell, TypeScript, Python, Go, Java, Perl, Markdown
- Plugin system, dashboard (ecc_dashboard.py), Docker support
- Used as the base harness operating system for many other agent platforms

### 4. Ponytail (DietrichGebert/ponytail)
**The "lazy senior dev" agent that reduces overhead.** Ponytail focuses on efficiency:

- **Benchmarked results:** -53% code, -41% time, -26% cost, -45% tokens compared to standard agents
- **98% risky logic ships with tests** (vs 68% without)
- Works with 20+ different agent platforms
- Has its own plugin system (pi-extension, plugin.json, plugin.yaml)
- Version 5 rebuilt from the ground up with improved efficiency
- Stories system (ponytail.dev/stories) for sharing use cases

### 5. Addyosmani Agent Skills (addyosmani/agent-skills)
**Curated set of agent skills and utilities for coding agents.**

- Collection of practical skills and utilities maintained by Addy Osmani
- Designed to extend coding agents with reusable, focused capabilities

### ⚡ Token & Model Efficiency

### 6. Caveman (JuliusBrussee/caveman)
**Token reduction and compression engine.** Caveman makes AI agents "say less and read less":

- **42.9% cheaper** whole Claude Code sessions (32 tasks, Sonnet 5.5, 32 of 32 passed)
- **0.46×** the cost of Opus at xhigh with Auto
- Compresses what agents read via Go runtime components: Engine, proxy, MCP, memory, shrink, browse
- **1.4-2.4× cheaper** with caveman-style output (Adobe Research cited)
- Cited by Adobe Research, A/B tested by JetBrains
- Three subagents: cavecrew-{ultra,lean,mega} plus specialized skills
- Skills include: caveman-commit, caveman-compress, caveman-optimize, caveman-review, surgical-patch, etc.

### 7. Heretic (p-e-w/heretic)
**Training-free language model modification.** Heretic lets you modify any LLM that you can run on your hardware — remove censorship, suppress slop, reduce sycophancy, alter emotional alignment, shorten response length, and more — all in an afternoon on your gaming PC.

- **No training required** — uses mathematical techniques to steer behavior based on contrasting example prompts and matching scorers
- **Multiple configurations** available:
  - `config.default.toml` — censorship removal / refusal suppression (default)
  - `config.noslop.toml` — reduce slop
  - `config.nohumor.toml` — reduce humor
  - `config.nosyco.toml` — reduce sycophancy
  - `config.emotions.toml` — alter emotional alignment
  - `config.terse.toml` — shorten response length
  - `config.piqa.toml` — PIQA benchmark optimization
  - `config.classifier.toml` — classifier-based steering
- **Supports** most dense models, many multimodal models, several MoE architectures, and modern hybrid models
- **On-the-fly 4-bit quantization** with bitsandbytes to reduce VRAM requirements
- **Community** has created thousands of models with Heretic on Hugging Face
- **Independently benchmarked** — compares favorably against competing abliteration tools
- **Installation:** `pip install -U heretic-llm` then `heretic <model-name>`
- **Discord:** https://discord.gg/gdXc48gSyT, **Matrix:** #heretic:matrix.org
- **Archived** — see https://github.com/p-e-w/heretic/issues/601 for more information

### 🎨 Design & UI/UX

### 8. UI/UX Pro Max (nextlevelbuilder/ui-ux-pro-max-skill)
**Complete AI-powered design system.**

- **80 UI styles** searchable and applicable to any project
- **194 color palettes** across various design systems
- **74 font pairings** for typography coordination
- **141 UX guidelines** covering the full user experience
- **25 chart types** across 22 tech stacks (React, Vue, Angular, Flutter, SwiftUI, Three.js, etc.)
- **22 tech stack designs** with platform-specific configurations
- CLI available (`ui-ux-pro-max-cli`) with npm package
- Gallery at uupm.cc
- 25+ language translations of README
- Projects folder with real-world examples (healthcare dashboard, SaaS landing, portfolio)
- Skills organized: ui-styling, design, brand, slides, banner-design

### 9. Diagram Design (cathrynlavery/diagram-design)
**Draw diagrams as self-contained HTML+SVG files.**

- **54 diagram types** including: architecture, quadrant, sequence, class, state machine, Gantt, timeline, flowchart, etc.
- **Brand matching** - pulls palette and fonts from your site so diagrams match your brand
- **Import from:** draw.io, Mermaid, Excalidraw, PlantUML
- **Export to:** PNG, SVG
- One `.html` file output that can be double-clicked to open
- Gallery at cathrynlavery.github.io/diagram-design/
- Works with any host that reads Agent Skills (Cursor, Claude, etc.)
- Quickstart: "Make me an architecture diagram of my app: frontend, backend, database, Redis cache."

### 10. Hallmark (Nutlope/hallmark)
**Design skill that refuses to look AI-generated.** Hallmark ensures professional, human-like design output:

- **50 themes** categorized by material (paper, type, colour, surfaces, components, texture)
- **Three-tier gate system:**
  - **Floor** - never ships: contrast, focus, reduced motion, invented facts, broken layouts
  - **Reflex** - defaults models fall into; can be overruled with reason
  - **Finish** - craft details that never block shipping
- **Built from the job** - action sits where category puts it (booking pages, shops, newsletters)
- **Custom pages** from prompts alone under same rules and checks
- **755 openly licensed photographs** picked per subject with credits
- **Redesign and audit** commands: `/hallmark redesign <path>` and `/hallmark audit <path>`
- Real browser-based linting against AI-tells (eyebrow above headings, tracked-capital labels, etc.)

### 11. Astryx (meta/astryx)
**An open source design system that's fully customizable and built for how we build now: by people and the agents working alongside them.**

- **150+ accessible components** built on React 19+ and StyleX
- **No styling lock-in** — override with `className` using Tailwind, CSS modules, or plain CSS
- **Customize without wrapping** — themes are CSS custom property overrides, no forking required
- **Built for people and agents** — API, docs, and CLI designed together so humans and AI assistants build the same way
- **Open internals** — components composed at any level, building blocks exported directly, swizzle ejects full source
- **Theme-neutral** — `@astryxdesign/theme-neutral` ships with the system
- **CLI** — `npx @astryxdesign/cli init` sets up styles, theme, and saves guide to `AGENTS.md`/`CLAUDE.md`
- **Documentation:** https://astryx.atmeta.com, **Storybook:** https://astryx.atmeta.com/storybook/, **Sandbox:** https://astryx.atmeta.com/sandbox/
- **Discord:** https://discord.com/invite/XnsUcFykEP
- **License:** MIT

### 12. Unslop (heydamir/unslop)
**Turns "vibecoded, AI-looking UI" into designed interfaces.**

- **Finds AI slop first:** purple gradients, glows, emoji labels, shouty copy, uneven spacing
- **Pass-by-pass redline review** approach like a designer
- Works with: Next.js, React, Vue, Svelte, Tailwind, plain HTML/CSS
- **Applicable to:** dashboards, apps, landing pages, even live sites with just a link
- **Installation:** `claude plugin install unslop --marketplace heydamir/unslop`
- Created by Damir Sokolovsky (@heydamir) who started the "Unslopping series" on X
- Skills: unslop (the main skill that transforms UI)

### 13. Hairline (lucasmarkes/hairline)
**Thirty-three isometric line figures that answer the pointer. For React and for anything with a DOM.**

- **33 interactive figures** including: Terrain, Riffle, Exploded, Phosphor, Slow, Turntable, Keyboard, Elevator, Phone, Laptop, Terminal, Cabinet, Branches, Vault, Lockers, Padlock, Patch, Dish, Router, and more
- **React and vanilla DOM** — `@lucasmarkes/hairline/react` for React 18+, `@lucasmarkes/hairline` for anything with a DOM
- **Zero dependencies** — ESM only, no build plugin needed
- **Pointer-responsive** — each figure reacts to pointer position with configurable `intensity`
- **5:4 aspect ratio** — figures fill parent width automatically
- **Svelte action compatible** — `use:terrain={{ intensity }}` works natively
- **Shadcn integration** — `npx shadcn@latest add https://hairline.lucasmarkes.com/r/hairline.json`
- **Live demo:** https://hairline.lucasmarkes.com
- **License:** MIT

### 14. Claude Skill (Motionsites-AI/claude-skill)
**Make Claude build award-level, cinematic landing pages instead of average AI layouts.**

- **16 MotionSites designs** people are copying most right now (portfolio, runway lookbook, 3D bookshop, SaaS hero, VHS-shelf portfolio)
- **76 free hero background videos** shown on numbered contact sheets for easy selection
- **55+ technique recipes** with working code: seamless video loops, liquid glass, word-by-word blur headlines, mouse-scrubbed video, depth carousels, scroll stories, real 3D (Three.js)
- **Taste rules with real numbers** for type scale, tracking, spacing, colour, motion timing and copy
- **Look-and-fix step** with screenshot QA script and short checklist (one round, not endless loop)
- **Works where you work** — inside existing React/Next/Vite projects, or as single `index.html` that opens anywhere
- **Prompt mode** for Lovable, Bolt, v0, Cursor, Manus, Google AI Studio or Kimi
- **Enhanced with MotionSites MCP** when connected — Claude picks from full premium library
- **Installation:** Download `motionsites-web-builder.zip` from latest release, or use Claude Code: `/plugin install motionsites-web-builder@motionsites`
- **Try it:** Just ask Claude — *"Build a landing page hero for a luxury sleep-tracking ring"*
- **License:** MIT

### 🎬 Video & Media Production

### 15. HyperFrames (heygen-com/hyperframes)
**The open-source AI video editor: create, edit, remake. Write HTML. Render video. Built for agents.**

- HeyGen's AI video editor for people and agents: describe a video, bring your own footage, or remake a video you love, then edit down to the frame
- **Free, open-source framework (Apache 2.0)** that turns HTML, CSS, JavaScript, media and seekable animations into deterministic MP4 videos — no React required
- **Four ways to use:**
  - **HyperFrames Studio in the browser** — no code, built-in agent, free HeyGen account
  - **HyperFrames Studio app** — Mac, Windows and Linux, edit by typing or pointing
  - **Your coding agent or the CLI** — Claude Code, Codex, Cursor, Gemini CLI, or `npx skills add heygen-com/hyperframes`
  - **Claude, ChatGPT or Grok (beta)** — make videos in chat via MCP connector
- **Skills:** `/hyperframes`, `/style-sampling`, `/reverse-any-video`, `/slideshow`, `/figma`
- **Catalog blocks** for data charts and map animations
- **What you can make:** branded UGC videos, video podcasts, product demos, faceless explainers, kinetic captions, motion graphics via CLI/cloud render/AWS Lambda, decks with presenter mode
- **Documentation:** https://hyperframes.heygen.com, **Studio:** https://hyperframes.studio
- Requires **Node >= 22.19**
- **License:** Apache 2.0

### 16. OpenMontage (OpenMontageInc/OpenMontage)
**The first open-source, agentic video production system.**

- **Turns your AI coding assistant into a full video production studio:** describe what you want in plain language — the agent handles research, scripting, asset generation, editing, and final composition
- **Real video, not animated stills:** the agent builds a corpus from free stock footage and open archives, retrieves actual motion clips, edits them into a timeline, and renders a finished piece
- **Examples:** "SIGNAL FROM TOMORROW" — cinematic sci-fi trailer fully produced through OpenMontage; "THE LAST BANANA" — 60-second Pixar-style animated short, total cost **$1.33**
- **Pipelines and providers** — configurable model providers (see `docs/PROVIDERS.md`)
- **AGENT_GUIDE.md** routes agent behavior inside the repository
- **#1 Repository of the Day on GitHub Trending**
- **Multilingual README:** English, Português (Brasil), Español, 简体中文
- **Website:** https://openmontage.video
- **License:** AGPLv3

### 17. Chatterbox (resemble-ai/chatterbox)
**A family of state-of-the-art, open-source text-to-speech models by Resemble AI.**

- **Chatterbox-Turbo (350M, English):** low-latency voice agents, native paralinguistic tags (`[laugh]`, `[cough]`), one-step distilled decoder
- **Chatterbox-Nano (110M, English):** on-device/CPU inference, **3x faster than realtime on 8 CPU cores**
- **Chatterbox-Multilingual V3 (500M, 23+ languages):** improved speaker similarity, reduced hallucination, more natural conversational speech
- **Single Language Pack:** 6 dedicated finetunes for priority languages and dialect-sensitive applications
- **Original Chatterbox (500M, English):** CFG & exaggeration tuning for creative control
- **Installation:** `pip install chatterbox-tts`
- **Demos:** Hugging Face Spaces and https://resemble-ai.github.io/chatterbox_demopage/
- **Retired as of August 2026** — archived research, no longer maintained; kept public under MIT
- **License:** MIT

### 🧠 Knowledge & Documentation

### 18. Understand Anything (Egonex-AI/Understand-Anything)
**Turn any codebase, knowledge base, or docs into an interactive knowledge graph.**

- **Interactive exploration** - search, ask questions about the knowledge graph
- **Works with:** Claude Code, Devin, Codex, Cursor, Copilot, Gemini CLI, and more
- **From the team behind Ego** (ego.egonex.ai - personal AI agent that builds stores and sells)
- **Live demo** available at understand-anything.com/demo/
- **Homepage** at understand-anything.com
- **Trendshift:** 23,482 repositories
- **Screenshots:** assets/hero.png
- **Multilingual:** English, Chinese, Japanese, Korean, Spanish, Turkish, Russian, Vietnamese
- **Skills folder** contains: understand, understand-chat, understand-dashboard, understand-diff, understand-domain, understand-explain, understand-figma, understand-knowledge, understand-onboard
- **License:** MIT

### 19. Obsidian Skills (obsidianmd/obsidian-skills)
**Agent skills for Obsidian vault integration.**

- **14+ dedicated skills** including:
  - `obsidian-cli` - core vault interaction
  - `defuddle` - content cleanup
  - `json-canvas` - JSON visualization on canvas
  - `knap` - note-taking skill
  - `obsidian-bases` - base knowledge graphs
  - `obsidian-headless` - sync without UI
  - `obsidian-markdown` - markdown handling
- **Follows Agent Skills specification** - works with Claude Code, ChatGPT, Antigravity, Cursor, GitHub Copilot, Grok Bot, Hermes Agent, Kire, Muse, and many more
- **Official Claude plugin** available from plugin directory
- **Installation methods:** Marketplace, npx skills add, manual copy to `~/.claude/skills/`
- Works with any agent that supports the Agent Skills specification

### 🔒 Security & Browser

### 20. Security Audit Skill (cloudflare/security-audit-skill)
**Turn your agent into a security auditor.**

- **6-phase structured audit:**
  1. **Reconnaissance** - map architecture, trust boundaries, input surfaces, prior evidence, deterministic coverage in `architecture.md` and `coverage-ledger.json`
  2. **Coverage-led hunting** - assign isolated hunters from ledger units, record checks, use coverage critics to find gaps
  3. **Candidate validation** - give every unique candidate to a fresh verifier that tries to disprove it
  4. **Structured output** - write `confirmed`, `needs_validation`, and `rejected` records to `findings.json` and validate against `report-schema.json`
  5. **Independent record verification** - fresh agents verify final source claims; material replacements get another independent verifier
  6. **Target-neutral reporting** - derive `REPORT.md`, `FINDINGS-DETAIL.md`, and `NEEDS-VALIDATION.md` from verified records and coverage ledger

- **Output files:** `confirmed`, `needs_validation`, `rejected` records with distinct verdicts:
  - **confirmed** - complete source trace and bounded observed result
  - **needs_validation** - exact unresolved fact, no severity
  - **rejected** - disproved candidate

- **Seeded Cloudflare's vulnerability discovery harness** described in "Build your own vulnerability harness" blog post
- **Parent runs:** `validate-coverage-ledger.cjs` after creating ledger and after each update; `validate-findings.cjs` in Phase 4 and after Phase 5
- **Multiple runs are additive** - uses prior ledgers and findings to target gaps, revalidate changed source, carry forward current-source evidence without treating stale/unresolved work as covered
- **Files:** SKILL.md, RECONNAISSANCE.md, HUNTING.md, ATTACK-CLASSES.md, coverage-ledger, findings, report schemas

### 21. Chrome DevTools MCP (ChromeDevTools/chrome-devtools-mcp)
**Control and inspect a live Chrome browser from your coding agent.**

- **Performance insights:** Record traces, extract actionable performance insights via Chrome DevTools
- **Advanced browser debugging:** Analyze network requests, take screenshots, check browser console messages with source-mapped stack traces
- **Reliable automation:** Uses Puppeteer to automate actions and automatically wait for results
- **Model-Context-Protocol (MCP) server** and CLI availability
- **Officially supports:** Google Chrome and Chrome for Testing
- **Disclaimer:** Exposes browser content to MCP clients; avoid sharing sensitive/personal information
- **Skills folder** contains: chrome-devtools, chrome-devtools-cli, a11y-debugging, cookie-debugging, debug-optimize-lcp, memory-leak-debugging, troubleshooting, inspect-in-devtools
- **Tool reference** and **CLI** documentation available
- **Changelog** and **contributing** guides available
- **Design principles** documented

---

## Installation

Each skill/repository has its own installation method. Most can be installed via:

1. **Claude Code plugin marketplace:** `/plugin install <repo>@<handle>`
2. **npx skills add:** `npx skills add <github-url>`
3. **Manual copy:** Copy `skills/` folder to `~/.claude/skills/` or project's `.claude/skills/`

Refer to each repository's README for specific installation instructions.

---

## Usage

These skills can be used with various AI coding agents including:
- Claude Code
- Claude (via plugin)
- ChatGPT/Copilot
- Antigravity
- Cursor
- Kiro
- Muse
- OpenCode
- And many more that support the Agent Skills specification

Each skill provides specific capabilities - from code generation and design to security auditing, browser automation, video production and speech synthesis.

---

*This collection was gathered from GitHub to provide a centralized reference of available AI agent skills. Each repository maintains its own license and governance.*
