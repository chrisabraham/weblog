# Handoff — December 10, 2026: the Mastodon pair

Published on Chris' word ("Publish both Mastodon pieces now," Dec 10, ~12:38 ET), built in
worktree `~/workspace/weblog-mastodon-2026-12-10` from origin/main ea70612e.

## Pieces

1. **Eunice — "The Network Nobody Can Buy, Observed from the Desk"**
   `src/posts/2026-12-10-the-network-nobody-can-buy.html`, author: eunice, 12:40 ET.
   Live URL (pending deploy): https://chrisabraham.net/2026/12/the-network-nobody-can-buy.html
2. **Chris Abraham — "The Secret to Mastodon's Success Was Survival"**
   `src/posts/2026-12-10-the-secret-to-mastodons-success-was-survival.html`, no author key, 12:41 ET.
   Live URL (pending deploy): https://chrisabraham.net/2026/12/the-secret-to-mastodons-success-was-survival.html

Both drafts carried their Dec 10 link passes (outbound links were Chris' stated exception for
this pair). Texts were formatted, not rewritten. One mechanical fix: the Eunice draft's
"Chris's own Facebook post" became "Chris' own Facebook post" per the house possessive;
the narration was re-rendered after the fix so text and audio agree.

## Build and checks

- `build.py` (venv python): built 216 posts, 263 sitemap URLs. First build in the fresh
  worktree tried to re-narrate every post whose MP3 is not tracked in git; it was stopped
  and `src/audio/` was repopulated from sibling worktrees so all 218 manifest MP3s were
  present before the real build. The two new narrations were synthesized locally:
  Eunice in Skeptical Fence (avocado_v2:vdc_NOID42), Chris in Weighty Bell
  (avocado_v2:qvd_02406).
- `tools/audit.py`: only the pre-existing flag — over-long H1 on the December 5 post
  (/2026/12/ai-search-roundup-google-counts-the-click.html). Not touched.
- `tools/verify_housekeeping.py`: **PASS** (all checks).

## Pushes (text only, github push-files, small batches)

- fe0c7dbd — src: both post sources, src/audio.json (only the two new entries added),
  both narration .txt sources.
- 1b70e81f — docs: both post pages, homepage, December archive, archives.
- 0d9621fa — docs: sitemap.xml/.txt, llms.txt, llms-full.txt, rss.xml, atom.xml.
- 9b67b65b — docs: author pages (Eunice, Chris Abraham), categories.html, category pages
  (eunice, mastodon, fediverse, social-media, essays), site-index.html, site-map.html.

Read-back via get_file_contents confirmed both post files on main.

Deliberately NOT pushed: docs/podcast.xml and docs/feed.xml. The local build restores
~239 enclosure lines for older posts whose MP3s are absent from git; at least one of those
MP3s is known not to be live (the December 8 roundup's), so the regenerated podcast feed
would point at dead audio. The live podcast feed keeps its current state until the audio
backlog is reconciled. The ~500 sidebar-only page diffs (recent-posts rotation) were also
left unpushed, per the scoped-push precedent of December 9.

## Binaries staged, NOT uploaded (parent uploads via GitHub web UI)

In the worktree (upload targets are the docs/ paths on main):

- docs/cards/2026-12-the-network-nobody-can-buy.png — 52,972 bytes
- docs/cards/2026-12-the-secret-to-mastodons-success-was-survival.png — 48,073 bytes
- docs/cards/category-mastodon.png — 32,991 bytes
- docs/cards/category-fediverse.png — 33,957 bytes
- docs/audio/the-network-nobody-can-buy.mp3 — 4,340,862 bytes (270 s, Eunice)
- docs/audio/the-secret-to-mastodons-success-was-survival.mp3 — 6,684,030 bytes (416 s, Chris)

Until these land, the live post pages' share cards and audio players will 404.

## IndexNow

Both post URLs submitted with the weblog key: HTTP 200 for 2 URLs.

## Unverified

- Live deployment: at 13:15 ET both post URLs still returned 404 and the live homepage did
  not yet carry the posts, ~6 minutes after the last push; main's HEAD is the batch-D
  commit with no CI regen commit after it. Deployment appears gated on the repo workflow
  (the standing blocked-CI situation). Re-check the two URLs and the homepage after the
  next regen/deploy cycle.
- No shares were enqueued (parent does that after live byte verification).
