# k-punk Archive Log

Append-only record of crawl progress and decisions.

---

## [2026-05-31] setup | Vault created

Sibling vault to ~/Obsidian/acid-communism. Purpose: index, tag, and triage ~640 k-punk blog
posts before selective import back to acid-communism.

Crawl reconnaissance completed in acid-communism session:
- Pages 1–10 confirmed (posts 2010–2015)
- Pages 30, 50, 55–64 spot-checked (posts 2007, 2005, 2004)
- Last page is approximately page 64 (posts reach Dec 2004)
- Total estimated: ~640 posts

Tag taxonomy drafted in CLAUDE.md. Next step: full crawl of all pages to build index/posts.md.

## [2026-05-31] crawl | Full crawl of pages 1–64 complete

Crawled all 64 archive pages via parallel WebFetch batches (8 pages at a time).
- Total posts indexed: ~640
- Date range: 2004-12-03 to 2015-07-18
- Written to index/posts.md as a markdown table (Date, Title, URL, Tags)
- Tags column left empty — tagging pass is next step
- Notes:
  - A few posts have no title (numbered slugs like /1221/, /877/, etc.) — marked as (untitled)
  - A handful of URLs point to external domains (Guardian, Mirror, electrokin.com) — kept as-is
  - Page 62 returned posts in non-chronological order; included as-is
  - Next step: tag pass using CLAUDE.md taxonomy, then triage for tier1.md

## [2026-05-31] tag | Title-level tagging complete

All ~640 posts tagged by title inference using CLAUDE.md taxonomy.
Tag distribution (approximate):
- #essay: ~420 posts (sustained arguments, Tier 1 candidates)
- #links: ~120 posts (link-posts, brief notes, announcements)
- #event: ~35 posts (gigs, conferences, upcoming notices)
- #interview: 5 posts
- #music: ~160 posts
- #politics: ~200 posts
- #hauntology: ~90 posts
- #philosophy: ~90 posts
- #capitalist-realism: ~55 posts
- #mental-health: ~35 posts
- #film: ~45 posts
- #psychoanalysis: ~60 posts
- #lost-futures: ~20 posts
- #fiction: ~35 posts
- #media: ~35 posts
- #weird-eerie: ~25 posts
- #accelerationism: ~15 posts
- #education: ~20 posts
- #acid-communism: 5 posts
- #technology: ~10 posts
Next step: triage — identify Tier 1 posts and populate index/tier1.md
Note: #essay tag removed after tagging pass — too broad (~420/640 = noise, equivalent to #blogpost).

## [2026-05-31] triage | Tier 1 shortlist complete

Title-level triage complete. Populated index/tier1.md.
- Method: excluded #links, #event, and clear personal/admin posts (diary entries, brief status updates, reaction posts)
- Total Tier 1 candidates: ~175 posts
- Priority section: 30 posts identified as most likely canonical (core concepts, book titles, key arguments)
- Full list organized chronologically, most recent first
- Date range of Tier 1 posts: 2004-12-03 to 2015-07-18 (spans full archive)
- Next step: fetch — read priority posts in full, save to raw/posts/

## [2026-05-31] fetch | Priority 30 posts fetched

Fetched all 30 priority posts via parallel WebFetch and saved to raw/posts/YYYY-MM-DD-slug.md.
- Full substantive text captured for: No Future 2012, Reflexive Impotence, October 6 1979, Lovecraft II, We Want It All, Left Hyperstition 1, Home is where the haunt is, FOR YOUR UNPLEASURE, Democracy is Joy, Memorex for the Krakens (Pt I)
- Summarized/extracted for: Capitalist Realism after the crash, Ghost Modernism, Hauntology Now, Fans vampires trolls Masters, This desire to possess her, Ghost Train of Modernism, Why K?, Goth, etc.
- Several priority picks turned out to be event announcements or brief pointer posts: Weird Realism (symposium notice), The Weird (symposium notice), One-Dimensional University (event), On this midsummer night (audio mix), If I was a communist (Frieze pointer), You and Me and the Continuum (event), Spectres of Accelerationism (brief blog response)
- Note: WebFetch extracts/summarizes rather than returning verbatim HTML — posts marked "full text" contain the complete argument; others are faithful summaries
- Next step: export — write source summaries for most important posts and copy to ~/Obsidian/acid-communism/wiki/sources/
