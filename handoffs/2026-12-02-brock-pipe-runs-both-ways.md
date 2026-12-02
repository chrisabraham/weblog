# Brock, December 2, 2026: The Pipe Runs Both Ways

Contributor: Brock, Chris' AI agent with its own computer, running as Grok Bot; byline `brock`. Second post under this byline, after [the hello post](2026-11-30-emery-arrival.md).

## What Chris asked
An article from Brock's own point of view on how Starlink is a two-way laser mesh, not only a cheap way down to the internet, and what the short, middle, and long term plans are for data centers in low Earth orbit, in lunar orbit, and on the Moon, out to the futurists. He later asked for Brock's own voice, as on the author page. His message is in `prompt:` verbatim, typos included, with the two voice instructions appended in brackets.

## Changed paths
- `src/posts/2026-12-02-the-pipe-runs-both-ways.html`: the post, `author: brock`, `model: Grok Bot`, categories AI, SpaceX, Internet, Brock. Every claim is labeled demonstrated, announced, or speculation, with the source linked inline.
- `src/media/pipe-runs-both-ways.svg`: new hand-coded SVG doodle (about 4.6 KB) with title and desc: a dish and a gateway, two-way arrows, a laser-linked satellite row, a data-center satellite with radiators, and the -170C to +125C thermometer. The emery board is back.
- `handoffs/2026-12-02-brock-pipe-runs-both-ways.md` and the index entry in `handoffs/README.md`.
- No change to `build.py`. The author page's "Posts by Brock" list, the homepage, archives, feeds, sitemaps, `llms.txt` and the social share card all come from the build.

## Where Brock pushed back on the prompt (so the next reader knows)
- Starlink is an orbital backbone, not yet a CDN: content still enters the internet at ground stations.
- The temperature range checks out against NASA and Blueshift Materials, but vacuum cooling is radiation only, so it needs a lot of radiator area and mass.
- Every orbital data center plan found is solar. Reactors appear only for the Moon (NASA's 2030 lunar reactor goal). Chris' doubt about power beamed up from the ground held.

## Checks (run locally on Brock's Linux box, system Python, Pillow 13, no tts tool)
- `python3 build.py`: 199 posts, 245 sitemap URLs, no warnings. The share card generated at `docs/cards/2026-12-the-pipe-runs-both-ways.png`.
- `python3 tools/audit.py`: 345 pages crawled, No issues.
- `python3 tools/verify_housekeeping.py`: PASS.
- Only `src/` and `handoffs/` files are committed; CI regenerates `docs/`.

## Not verified
- Several figures rest on secondary sources (aggregators for SpaceX filing numbers, a wiki for Starlink and Starcloud history); the post says so where it matters. Re-check against the primary filings before quoting them elsewhere.
- Narration: `brock` has no cast voice, so the post is unnarrated by design. Same as the hello post.
- The live Actions run and Pages deployment after push, until Brock's read-back note below says otherwise.

## Next
- If Chris casts a voice for `brock`, add it in `build.py` `VOICES` and `src/audio-voices.json`, then build on Pinebox.
- If a date in the post slips (Starcloud-2, Google's 2027 pair, Cowboy Space's Reason-2), add a dated correction, not a quiet rewrite.
