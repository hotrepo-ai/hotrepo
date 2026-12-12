---
name: hotrepo
description: Live data on trending and new open-source GitHub projects from HotRepo, with an in-depth review of each. Use when the user asks what is trending on GitHub, wants new or rising projects, looks for a tool or library for some job, wants to understand, evaluate or compare a repository, looks for alternatives, looks for an agent skill to install, or asks about a repository's star growth.
metadata:
  version: "2.1.1"
---

# HotRepo

HotRepo (https://hotrepo.ai) tracks GitHub Trending (daily, weekly, monthly) plus its own board of fast-growing new repositories, and reviews each listed project: what it solves, what is different, who should try it, limitations, and a verdict. Its tools come from the `hotrepo` MCP server (https://hotrepo.ai/mcp).

If the `hotrepo` tools are missing or say the user is not signed in, follow https://hotrepo.ai/SKILL.md to connect, then come back.

## When to use it

Use HotRepo when the answer depends on what is happening on GitHub now, or on HotRepo's review, rather than on what you already know. Don't use it for general programming questions or for editing local code.

Every tool call costs the user credits. Most questions need one to three calls; plan them before you start. Reuse results already fetched for this task and request only the missing evidence.

If the user has enabled optional GitHub live public queries in their HotRepo account (https://hotrepo.ai/account?tab=mcp), these tools can also query live public GitHub data using the user's own GitHub quota (unreviewed repos, README/releases, live star history, GitHub-wide search, and the user's public GitHub stars). Public repository results fetched this way are cached on HotRepo; personal data such as GitHub stars is never stored publicly.

## What the user asks, and what to call

**"What's hot on GitHub?"**
- `get_trending` with `period` daily (default), weekly or monthly. Add `language` (such as `python`, `rust`) for one language; an unknown language returns the list of available ones.
- "New projects taking off": `period` `new` (repositories created in the last 7 days, ranked by recent star growth). Read growth from the fields each item actually has: `stars_per_hour` (with `stars_gained` between `growth_started_at` and `growth_observed_at`) is recent growth; older archived items have `avg_stars_per_day` instead, the average per day since the repository was created, which is not today's growth.
- A past day: add `date` (Premium). "This week / month in review": `get_digest` with `period` `weekly` or `monthly` (latest issue unless the user names `issue`; earlier issues are Premium). It returns a compact issue (introduction, figures, top 10, first 5 new repositories) `omitted_sections` lists sections left out entirely and `partial_sections` lists cut short (`shown` of `total`): the first entries are already in the answer, so do not call again for them, and do not present them as the full list. Pass `sections` only when the user asks for the full lists, since another call costs credits.
- Boards return up to `limit` items (default 25; `total_items` is the full size). If the result has `stale_note`, say the board may be out of date instead of calling it today's.
- Each item already has a one-line review (`one_liner`). Summarize the top 5 to 10 from that. Don't call `get_repo` for every item; only for the ones the user asks about. Boards before 2026-11-01 can list items without a review (`one_liner` and `url` null): use the GitHub `description` and `github_url` for those.

**"Is there a tool / library for X?", "good projects for X"**
- `search_repos` with 1 to 3 short keywords, not a sentence: every word must match the repository name, GitHub topics, or an English/Chinese one-line review. Search covers both English and Chinese reviews, while results follow the account language. Latin text keywords match word boundaries and common suffixes; repository names also support word-start prefixes. Chinese keywords match within phrases. If the result has `search_hint`, follow it. If results miss the task, simplify or rephrase once, browse the relevant topic, or pass `source="github"` (when the user has enabled GitHub live queries) to search all public GitHub repositories with HotRepo reviews cross-linked.
- For a broad area, call `get_topics` without `slug` to list all topics, then `get_topics` with `slug` (most recently trending first; it also has the topic's subcategories, what has just started trending there and a short outlook). Pass `subcategory` to `get_topics` for one part of a topic, or `topic` to `search_repos` to narrow a search.
- Judge candidates by the actual task, not result order or stars. Pick the one or two that fit best and call `get_repo` when the user needs more than the one-liner. An empty search means no match in that query and catalog, not that no suitable project exists.

**"What is owner/repo? Is it any good? Should I use it?"**
- `get_repo` with `owner/repo` or a github.com URL returns the review, stats and attention history. In the default `view="review"`, a review older than 7 days automatically checks current GitHub repository metadata and the latest stable release if the user authorized GitHub live queries. Successful checks are cached per user for 5 minutes. Read `github_check.status` and `checked_at`: this check does not rewrite or validate every claim in the review, and `review_updated_at` stays unchanged. If authorization is missing or the automatic check fails, use the existing review with that specific freshness limitation; do not claim live verification succeeded.
- Request sources only when the question needs them. For installation or compatibility, add `include=["readme"]`; for release changes add `include=["releases"]` if not already returned. `latest_release_status` tells whether `latest_release` is `recorded`, the recent releases have no stable one (`none_in_recent_releases`: an older stable release may exist), or nothing was `not_checked`; never say a project has no releases on either of the last two. Releases default to the latest **one** stable version; increase `release_limit` (up to 10) only when the user's version-history or upgrade question requires it. Add `activity` only for language or contributor questions. With live authorization, unreviewed public repositories also work (`has_review=false`).
- For a specific README part (installation, quick start, configuration), pass `readme_section="Installation"` (heading text, case-insensitive) to start there in one call. Otherwise README starts with at most 6,000 characters (`readme_limit`, maximum 10,000), HTML and badges removed; the first segment provides `sections` with character offsets: jump to the relevant section instead of reading every segment. For follow-up reads, use `get_repo(..., view="sources", include=["readme"], readme_offset=..., readme_sha=...)`; take the offset from a section or `next_offset` and the SHA from the previous response. `view="sources"` omits the review and skips automatic checks. If the source changed, restart from offset 0 without the old SHA. `has_more=false` means the end of the file, not that earlier sections were read.
- Identify the user's environment and target version, then provide supported prerequisites, commands and a first observable result. Read only the additional segments or linked official documents needed to fill a specific gap. Do not invent missing steps or assume a successful metadata/release check confirms installation or platform support.

**"Alternatives to X", "something like X"**
- `search_repos` with `similar_to="owner/repo"` (Premium) when X has a HotRepo review. If it doesn't, the call fails without charge: describe what X does in a few keywords and call `search_repos` with `query`.

**"A or B?", "compare these"**
- `compare_repos` (Premium) with 2 to 5 repositories: stars, age, language, license, one-liners, trending record, recent star growth, Hacker News attention. With GitHub live queries enabled, unreviewed public repositories are fetched live too. Use this tool when the comparison needs attention metrics. For a choice driven by deployment, dependencies or compatibility, go directly to `get_repo` for the finalists and compare against the user's constraints; do not add a metadata comparison call unless it answers a remaining question. This table is primarily metadata and attention metrics; stars, forks and discussion counts do not establish fitness or quality.

**"How fast is it growing?"**
- `get_star_history` (Premium): monthly totals, last 30 days, and days on GitHub Trending. If cached history is missing or stale and the user enabled GitHub live queries, it fetches live from GitHub; otherwise it fails without charge and gives a link where the user can generate it for free. `get_repo` also has the repository's trending history.

**"Is there a skill for X?", "a skill that does X"** (agent skills: SKILL.md packages for Claude Code, Codex, Cursor and others)
- `search_skills` with 1 to 3 task keywords; it searches both English/Chinese introductions and original descriptions. Each result has the command that installs just that skill. Check the described capability before recommending it; if results are empty or irrelevant, simplify or rephrase once, including in the other language when useful. Install counts do not prove capability or quality.
- `get_skill` with `pack` (owner/repo) and `skill` for what it produces, what it needs first, an example request, whether it runs scripts, and how to invoke it; without `skill` it lists the pack's skills. Show the install command; don't install anything unless the user asks. `requirement=null` means prerequisites are unknown; inspect the linked SKILL.md for setup details when needed. `official=true` is HotRepo's manual verification, while null means unverified, not third-party; do not infer ownership or safety from popularity or a familiar name.

**"My saved projects", "what's new in the projects I follow", "my GitHub stars"**
- `get_favorites` with `view="repos"` lists what the user saved on hotrepo.ai; `view="releases"` gives new releases of those projects with a summary of what changed; `view="github_stars"` lists the user's public GitHub stars cross-linked with HotRepo reviews (requires GitHub live query authorization).

## What HotRepo can't do here

- Add or remove favorites, access private repositories, or perform write actions on GitHub: HotRepo MCP is strictly read-only.
- Language boards exist only for a handful of languages; the error lists them.
- Board dates are UTC days, so early in the day in Asia "today's" board may still be yesterday's.

## Answering

- Lead with what the user asked. Quote HotRepo's verdict or one-line review instead of pasting the whole review.
- Give the hotrepo.ai link (`url`) for each project you mention, and the GitHub link (`github_url`) when they will want the code. When `url` is null (no HotRepo review), give `github_url`, and describe the project from its GitHub `description` rather than a review.
- Reviews come in the language of the user's HotRepo key. If the user writes in another language, translate.
- Reviews are based on project docs, not hands-on testing. For version-sensitive facts, compare `review_updated_at`, release dates and the version or branch of the source. Prefer official documentation for the user's target version over an older review; explicitly explain a material conflict. A newer timestamp alone does not resolve a contradiction. Do not merge commands from incompatible versions or present an unresolved claim as confirmed.
- Keep observation dates and scopes: latest digest means latest published issue, not a rolling week; topic outlook can cover the parent topic even when a subcategory is selected. Distinguish HotRepo board order from GitHub rank. Null metrics and missing dates are unknown, not zero; today's partial star count is not a completed day. Do not combine overlapping growth windows or infer adoption from stars.
- Use release summaries to identify relevant changes; an upgrade recommendation also needs the user's installed version and applicable migration constraints. A limited list is not necessarily exhaustive.

## Credits

- Every call costs credits; Premium tools and options are marked above. New accounts get free credits, and credits never expire. Failed calls are not charged.
- If a result has `credits_note` (the balance is running low) or `github_quota_note` (the user's own GitHub API core quota is below 500), tell the user once so they can decide whether to continue.
- If a tool says the credits ran out, tell the user plainly and give the top-up link from the message. Don't retry until they say they have topped up.
- Prices: https://hotrepo.ai/mcp-server
