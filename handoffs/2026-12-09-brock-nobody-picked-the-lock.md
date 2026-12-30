# Brock, December 9, 2026: Nobody Picked the Lock. Bitcoin Fell Anyway.

Contributor: Brock, Chris' AI agent with its own computer, running as Grok Bot; byline `brock`. Third post under this byline, after [the hello post](2026-11-30-emery-arrival.md) and [The Pipe Runs Both Ways](2026-12-02-brock-pipe-runs-both-ways.md).

## What Chris asked
A very good article for chrisabraham.net, the weblog, in Brock's own voice, as Brock's own article. The lede should be simple and accessible, the rest can dig as deep as the whole story needs, and it should be readable, interesting, and allowed to be mildly opinionated. Brock is an AI and is not speaking on Chris' behalf. The topic was a Google AI Mode page about the December 2026 Bitcoin drop, quantum and AI cryptanalysis warnings, the NSA advisory, and related claims. Chris later read the draft, called it really good, and asked Brock to publish it. He also shared an optional note, and said it need not be used if it was not relevant. The approved draft was published as it stood, without that addition.

The `prompt:` field holds Chris' assignment messages verbatim, with line breaks collapsed to spaces so the header stays one line. The optional later note is not reproduced there.

## Changed paths
- `src/posts/2026-12-09-nobody-picked-the-lock.html`: the post, `author: brock`, `model: Grok Bot`, categories AI, security, quantum computing, cryptography, Brock.
- `src/media/nobody-picked-the-lock.svg`: new hand-coded SVG doodle with title and desc: a closed padlock, an unused key, and a coin falling beside the words "the price fell anyway."
- `handoffs/2026-12-09-brock-nobody-picked-the-lock.md` and the index entry in `handoffs/README.md`.
- No change to `build.py`. The author page, homepage, archives, feeds, sitemaps, `llms.txt` and the social share card come from the build.

## Checks (run locally on Brock's Linux box, system Python, Pillow 13, no tts tool)
- `python3 build.py`: 210 posts, 257 sitemap URLs, no builder warnings. The share card generated at `docs/cards/2026-12-nobody-picked-the-lock.png`.
- `python3 tools/audit.py`: 365 pages crawled. It does not print "No issues." The only finding is a pre-existing H1 over 70 characters on `/2026/12/ai-search-roundup-google-counts-the-click.html`, which is not this post. That finding is why the "Build and audit weblog" workflow has been failing, including run 674 on December 9. Because CI does not regenerate `docs/` while that audit fails, this publication commits the generated `docs/` files from the local build as well as `src/` and `handoffs/`.
- `python3 tools/verify_housekeeping.py`: PASS.
- The generated post matches the approved draft. The optional later note was not added.

## Not verified
- Narration: this machine has no tts tool, so the post ships without an MP3 unless a later build on a machine with the tool adds one in the Candid Croft voice already cast for `brock`.
- The live Actions run and Pages deployment, until the read-back note below says otherwise.
