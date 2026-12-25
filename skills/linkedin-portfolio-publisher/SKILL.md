---
name: linkedin-portfolio-publisher
description: End-to-end LinkedIn growth and portfolio cross-publishing workflow. Generates hooks, writes LinkedIn posts and matching portfolio blog articles, strips AI slop (humanizer + AI check), reviews drafts, plans content calendars, drafts comments/replies, optimizes profiles, and publishes to both LinkedIn (via MCP) and your personal portfolio blog/CMS after explicit approval. Use when the user asks to write, humanize, review, or publish a LinkedIn post, cross-post to their portfolio/blog, generate hooks, plan LinkedIn content, or draft LinkedIn comments.
---

# LinkedIn & Portfolio Cross-Publisher

A complete, human-first workflow for writing, humanizing, reviewing, and dual-publishing content to **LinkedIn** and your **personal portfolio blog/CMS**.

## Core Capabilities (11-in-1 Modular Workflow)

1. **Hook Generator** — Draft 3–5 opening hooks using proven patterns (see `references/hook-formulas.md`) before writing the full post.
2. **Post Writer (LinkedIn)** — Turn raw notes, links, or shipped work into a crisp, scannable LinkedIn post (Hook → Context/Problem → Concrete Proof/Takeaway → Discussion Prompt).
3. **Portfolio Post Writer** — Adapt the same core idea into a deeper, evergreen portfolio blog article (structured with `title`, `slug`, `excerpt`, `problem`, `strategy`, `body` in Markdown, `tag`, `read_time`, and optional `layout`/`diagram`).
4. **Humanizer (Anti-AI-Slop)** — Strip robotic phrasing, banned AI clichés, excessive em dashes, forced triads, and filler (see `references/humanizer-checklist.md`). If a local `humanizer` skill is installed, apply its rules too.
5. **AI Checker** — Audit the draft for detectable AI tells (uniform sentence length, abstract nouns, throat-clearing openers, generic wrap-ups) and rewrite flagged lines.
6. **Post Reviewer** — Score the final draft on hook strength, specificity, readability, and voice fidelity before showing it to the user.
7. **Content Planner** — Map weekly/monthly content pillars (build logs, teardowns, lessons learned, contrarian takes) so posts compound instead of repeating.
8. **Post Scheduler** — Propose optimal posting slots and maintain a simple schedule queue.
9. **Comment Writer** — Draft concise, high-signal comments on other creators' posts (add an observation, real experience, or sharp question—never generic praise).
10. **Reply Assistant** — Draft natural replies to comments on your own posts to keep threads alive.
11. **Profile Optimizer & Engagement Finder** — Audit headline, About section, and Featured cards for conversion clarity; identify target accounts/topics to engage with consistently.

---

## Dual-Publishing Workflow (LinkedIn + Portfolio)

### Step 1: Load Local Config (if present)
Check `~/.config/linkedin-portfolio-publisher/config.json` (never commit this file to git). Example schema:

```json
{
  "author": "Your Name",
  "portfolioUrl": "https://example.com",
  "portfolioRepoPath": "/absolute/path/to/your/portfolio",
  "portfolioAdapter": "markdown | php-cms | json",
  "postsPath": "content/posts",
  "defaultVisibility": "PUBLIC",
  "defaultPortfolioStatus": "published"
}
```

If no config exists, ask the user where their portfolio lives (or publish to LinkedIn only).

### Step 2: Draft Both Versions Together
From the user's topic, link, or rough notes:
1. Propose **3 hook options** (from `references/hook-formulas.md`) or pick the sharpest one if the user wants speed.
2. Write the **LinkedIn version**:
   - 120–250 words (tight, mobile-scannable, short paragraphs).
   - Lead with a real hook in the first 2 lines (before the "...more" fold).
   - Include concrete details (numbers, real tools, what broke, what worked).
   - End with a genuine question or link to the full portfolio breakdown.
3. Write the **Portfolio version**:
   - Deeper technical/strategic breakdown (`##` sections, 3–5 min read).
   - Include `slug`, `title`, `excerpt`, `tag`, `read_time`, `published_date` (`YYYY-MM-DD`), `problem`, `strategy`, and Markdown `body`.
   - Keep both pieces aligned so the LinkedIn post can point to `<portfolioUrl>/blog/<slug>` (or equivalent route).

### Step 3: Humanize & Review Pass (Mandatory)
Before presenting drafts to the user, run every draft through `references/humanizer-checklist.md`:
- Remove banned AI clichés (`delve`, `tapestry`, `seamlessly`, `transformative`, `meticulously`, `game-changer`, `unlock`, `in today's fast-paced world`, `it's not just X, it's Y`).
- Replace overuse of em dashes (`—`) with periods, commas, or parentheses.
- Vary sentence lengths; cut throat-clearing intros and preachy one-line closers.

### Step 4: Approval Gate (Mandatory)
**NEVER publish live without explicit user approval.**
Show the user:
- The final **LinkedIn post** (plus optional image/link card details)
- The final **Portfolio post** metadata (`title`, `slug`, `tag`, `status`) and summary/body
- Ask: *"Publish both live, save portfolio as draft first, or tweak anything?"*

### Step 5: Publish to Portfolio
Use the adapter configured in `~/.config/linkedin-portfolio-publisher/config.json`:
- **`markdown` / `mdx` adapter**: Write `<portfolioRepoPath>/<postsPath>/<slug>.md` (or `.mdx`) with standard YAML frontmatter. Commit/push only if the user asks.
- **`php-cms` adapter** (e.g., SQLite/MySQL `blog_posts` table with `cms_blog_save()`):
  - Save via the site's PHP helper (`cms_blog_save($record)`) using a safe CLI PHP invocation reading JSON from stdin (never interpolate untrusted text into shell strings).
  - Verify the saved record by querying `cms_blog_get_by_slug($slug, true)`.
- **`json` adapter**: Append/upsert the post object into the configured JSON file.

### Step 6: Publish to LinkedIn (via MCP)
1. Call `linkedin_status` (on the `linkedin` MCP server) to confirm authentication.
2. Call `linkedin_create_post` with:
   - `text`: final approved LinkedIn post text
   - `visibility`: `"PUBLIC"` (or `"CONNECTIONS"` if requested)
   - Optional `imagePath` + `imageAlt`, OR `url` + `urlTitle` + `urlDescription` (note: `url` is ignored if `imagePath` is set)
3. Return the LinkedIn post result and the portfolio post URL/slug to the user.
