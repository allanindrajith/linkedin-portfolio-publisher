# LinkedIn & Portfolio Cross-Publisher Skill

An open-source Agent Skill (`SKILL.md`) for **Antigravity, Claude Code, Codex, and Cursor** that turns raw notes, links, or shipped work into humanized, ready-to-publish **LinkedIn posts** and matching **portfolio blog articles**—with built-in publishing via LinkedIn MCP and pluggable portfolio adapters.

## Install

```bash
npx skills add allanindrajith/linkedin-portfolio-publisher
```

Or globally:

```bash
npx skills add allanindrajith/linkedin-portfolio-publisher -g -y
```

## What's Included

Combines an 11-part LinkedIn growth workflow with portfolio cross-publishing in a single modular skill:

1. **Hook Generator** — 21 proven LinkedIn hook formulas (`references/hook-formulas.md`)
2. **LinkedIn Post Writer** — Mobile-scannable posts with concrete proof
3. **Portfolio Blog Writer** — Deeper Markdown/CMS breakdowns synced with your LinkedIn post
4. **Humanizer** — Strips AI slop, em-dash spam, and cliché phrasing (`references/humanizer-checklist.md`)
5. **AI Checker** — Audits drafts for structural AI tells
6. **Post Reviewer** — Quality gate before publishing
7. **Content Planner** — Weekly/monthly content pillar mapping
8. **Post Scheduler** — Posting cadence and slot planning
9. **Comment Writer** — High-signal comments for other creators' threads
10. **Reply Assistant** — Natural replies to keep your own threads active
11. **Profile Optimizer & Engagement Finder** — Headline, About, Featured audit & engagement strategy

## Local Configuration (Optional, Kept Private)

Create `~/.config/linkedin-portfolio-publisher/config.json` on your machine so your agent knows where to save portfolio posts (never commit this file to a public repo):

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

Supported `portfolioAdapter` values:
- `markdown` — Writes `.md` / `.mdx` files with YAML frontmatter to `postsPath`
- `php-cms` — Saves to a PHP/SQLite/MySQL blog table via your site's `cms_blog_save()` helper
- `json` — Upserts into a local JSON posts file

### LinkedIn Publishing
Requires a configured LinkedIn MCP server exposing `linkedin_status` and `linkedin_create_post`. The skill always shows final drafts and asks for explicit approval before publishing.

## License

MIT
