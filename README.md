<div align="center">

# LinkedIn & Portfolio Cross-Publisher

**Write once, strip the AI slop, and publish to both LinkedIn and your personal portfolio blog.**

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=for-the-badge)](./skills/linkedin-portfolio-publisher/SKILL.md)
[![Install via skills.sh](https://img.shields.io/badge/Install-npx%20skills%20add-0A66C2?style=for-the-badge)](#quick-install)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](./LICENSE)

Works with **Antigravity**, **Claude Code**, **Codex**, and **Cursor**.

</div>

---

## How It Works

```mermaid
flowchart LR
    A[Raw Notes / Shipped Work] --> B[Hook Generator\n21 Formulas]
    B --> C1[LinkedIn Post\n120-250 words]
    B --> C2[Portfolio Article\nDeep Markdown / CMS]
    C1 --> D[Humanizer + AI Check\nZero Slop Pass]
    C2 --> D
    D --> E{Approval Gate\nUser Reviews Drafts}
    E -->|Approved| F1[LinkedIn MCP\nlinkedin_create_post]
    E -->|Approved| F2[Portfolio Adapter\nMarkdown / PHP CMS / JSON]
```

1. **Drop rough notes, a repo, or a link.** No blank-page friction.
2. **Generate hooks + dual drafts.** One tight, scannable post for LinkedIn; one deeper breakdown for your portfolio blog.
3. **Run the Humanizer & AI-Check pass.** Strips banned clichés, em-dash spam, forced triads, and filler.
4. **Approve before anything goes live.** Nothing publishes until you sign off on the exact text.
5. **Dual-publish in one step.** Posts to LinkedIn via MCP and saves to your portfolio via a local, private config adapter.

---

## Quick Install

```bash
npx skills add allanindrajith/linkedin-portfolio-publisher
```

Install globally across all detected agents:

```bash
npx skills add allanindrajith/linkedin-portfolio-publisher -g -y
```

---

## 11-in-1 Modular Workflow

| # | Module | What It Does |
|---|---|---|
| 01 | **Hook Generator** | Generates 3–5 scroll-stopping openers from [21 proven hook formulas](./skills/linkedin-portfolio-publisher/references/hook-formulas.md) |
| 02 | **LinkedIn Post Writer** | Converts raw notes or shipped work into short, mobile-readable posts |
| 03 | **Portfolio Post Writer** | Expands the same idea into a structured evergreen article (`slug`, `excerpt`, `problem`, `strategy`, `body`) |
| 04 | **Humanizer** | Strips robotic AI phrasing, cliché buzzwords, and em-dash overuse ([checklist](./skills/linkedin-portfolio-publisher/references/humanizer-checklist.md)) |
| 05 | **AI Checker** | Flags uniform sentence cadence, throat-clearing openers, and preachy closers |
| 06 | **Post Reviewer** | Scores hook strength, specificity, and voice fidelity before presenting drafts |
| 07 | **Content Planner** | Maps weekly/monthly content pillars (build logs, teardowns, lessons, contrarian takes) |
| 08 | **Post Scheduler** | Plans posting cadence and maintains a queue |
| 09 | **Comment Writer** | Drafts concise, high-signal comments on other creators' posts |
| 10 | **Reply Assistant** | Drafts natural replies to keep your own threads active |
| 11 | **Profile Optimizer & Engagement Finder** | Audits headline, About, and Featured cards; surfaces accounts/topics to engage with |

---

## Portfolio Adapters (Private Local Config)

Keep your personal paths and site config **outside** any public repo by creating `~/.config/linkedin-portfolio-publisher/config.json`:

```json
{
  "author": "Your Name",
  "portfolioUrl": "https://yoursite.com",
  "portfolioRepoPath": "/absolute/path/to/your/portfolio",
  "portfolioAdapter": "markdown",
  "postsPath": "content/posts",
  "defaultVisibility": "PUBLIC",
  "defaultPortfolioStatus": "published"
}
```

| Adapter | Target | Behavior |
|---|---|---|
| `markdown` | Next.js / Astro / Hugo / Eleventy | Writes `<slug>.md` or `.mdx` with YAML frontmatter to `postsPath` |
| `php-cms` | Custom PHP + SQLite/MySQL blog | Saves via your site's `cms_blog_save()` helper using safe stdin JSON |
| `json` | Static JSON data file | Upserts the structured post record into your posts JSON file |

> **LinkedIn Publishing:** Requires any LinkedIn MCP server exposing `linkedin_status` and `linkedin_create_post`.

---

## Example Prompts

- *"Write a LinkedIn post and matching portfolio article about the feature we just shipped."*
- *"Give me 5 LinkedIn hooks for this build log, then humanize the best one."*
- *"Review this draft for AI slop and tighten the first 2 lines."*
- *"Draft 3 sharp comments on this post without sounding like a bot."*

---

## Repository Structure

```text
linkedin-portfolio-publisher/
├── README.md
├── LICENSE
└── skills/
    └── linkedin-portfolio-publisher/
        ├── SKILL.md
        └── references/
            ├── hook-formulas.md
            └── humanizer-checklist.md
```

---

## License

MIT — built and open-sourced by [Allan Indrajith](https://github.com/allanindrajith).
