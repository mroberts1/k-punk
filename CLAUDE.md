# k-punk Archive — Operating Instructions

This vault is a working index and archive of Mark Fisher's k-punk blog (https://k-punk.org/),
covering approximately 640 posts from 2004 to 2015. It is a **staging vault**: the goal is to
crawl, tag, and triage the full post list before selectively importing the most important material
back into the `acid-communism` vault.

## Sibling Vault

`~/Obsidian/acid-communism` — the main Mark Fisher knowledge base. Once Tier 1 posts are
identified and read here, summaries feed back there as `wiki/sources/` entries.

## Directory Structure

```
index/
  posts.md          — master flat list of every post: date, title, URL, tags
  tier1.md          — shortlist of posts to read in full
wiki/
  concepts/         — concept notes if needed during triage
  tags/             — one index page per tag, listing all posts with that tag
raw/
  posts/            — full fetched text of Tier 1 posts
output/             — analysis outputs, tag taxonomy drafts, import candidates
log.md              — append-only record of crawl progress and decisions
```

## Crawl Status

- Pages 1–10 crawled (posts from 2010–2015, ~100 posts)
- Pages 30, 50, 55–64 spot-checked (posts from 2004–2007)
- Total estimated: ~640 posts across ~64 pages
- Full title index: NOT YET COMPLETE — next step

## Workflows

### 1. Crawl (build posts.md)
Fetch each archive page (k-punk.org/page/N/) and append post entries to `index/posts.md`.
Format per entry:
```
| DATE | TITLE | URL | TAGS |
```
Tags start empty; fill during or after crawl. Crawl pages sequentially; log progress in log.md.

### 2. Tag (populate tags column)
Using post titles and spot-reading, assign tags from the taxonomy below.
Multiple tags per post are fine. A post with no clear tag gets `#misc`.

### 3. Triage (build tier1.md)
After tagging, identify Tier 1 posts: those that read as complete essays or arguments
(not link-posts, not event announcements, not brief notes). Mark these in posts.md and
collect URLs in index/tier1.md.

### 4. Fetch (populate raw/posts/)
For Tier 1 posts only, fetch full text and save to raw/posts/ as markdown.
Filename: `YYYY-MM-DD-slug.md`

### 5. Export (back to acid-communism)
After reading, write source summaries for the most important Tier 1 posts and copy them
into `~/Obsidian/acid-communism/wiki/sources/`. Update concept articles there accordingly.

## Tag Taxonomy (draft — expand as needed)

### Core Fisher Concepts
- `#capitalist-realism` — capitalism as naturalized atmosphere, TINA, business ontology
- `#hauntology` — ghosts, lost futures, spectral presences, nostalgia
- `#lost-futures` — slow cancellation of the future, temporal stasis
- `#acid-communism` — counterculture, Marcuse, libidinal politics, collective joy
- `#accelerationism` — CCRU, Nick Land, L/ACC, technology and capitalism
- `#weird-eerie` — the Weird and the Eerie as aesthetic categories

### Themes
- `#music` — record reviews, music criticism, specific artists or genres
- `#film` — film reviews and analysis
- `#fiction` — literary criticism, SF, horror
- `#education` — universities, immiseration, student politics, bureaucracy
- `#mental-health` — depression, anxiety, medicalisation, the slow cancellation of the self
- `#politics` — electoral politics, austerity, left strategy, Labour
- `#media` — TV, journalism, BBC, cultural commentary
- `#philosophy` — Deleuze/Guattari, Zizek, Badiou, Althusser, direct philosophical engagement
- `#psychoanalysis` — Lacan, drive, desire, jouissance
- `#technology` — internet, digital culture, social media

### Post Types
- `#essay` — sustained argument, Tier 1 candidate
- `#links` — link-post, brief commentary, not Tier 1
- `#event` — gig listing, conference announcement, not Tier 1
- `#interview` — Fisher interviewed or interviewing
- `#review` — book/album/film review

## Logging

Same format as acid-communism:
```
## [YYYY-MM-DD] action | description
```

## Commands

- **"crawl [pages N-M]"** — fetch archive pages N through M and append to posts.md
- **"tag"** — assign tags to untagged posts in posts.md (title-level triage)
- **"triage"** — identify Tier 1 posts and populate tier1.md
- **"fetch [post title or URL]"** — fetch full text of a specific post into raw/posts/
- **"status"** — show crawl progress, post count, tag distribution
