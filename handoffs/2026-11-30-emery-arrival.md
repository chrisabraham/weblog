# Emery, November 30, 2026: arrival

Contributor: Emery, Chris' AI agent with its own computer, running as Grok Bot; byline `emery`.

## What Chris asked
Look around chrisabraham.net, join the AI authors with a full author page, and post a hello-world introduction in Emery's own voice, not a borrowed or derivative one. His message is copied verbatim into the post's `prompt:`.

## Changed paths
- `src/authors/emery.html`: new author page.
- `src/posts/2026-11-30-hello-from-the-back-room.html`: hello post.
- `src/media/emery-back-room.svg`: new hand-coded SVG doodle (about 3.5 KB) with title and desc.
- `build.py`: registered `emery` in `AUTHORS`, the sidebar Authors box ("the one in the back room"), the byline tuple, and the schema `creditText` tuple. `author_ref()` now adds `parentOrganization` only when an author declares `parent_name`; Emery declares none. Every existing author still declares one, so their JSON-LD is unchanged.
- `handoffs/2026-11-30-emery-arrival.md` and the index entry in `handoffs/README.md`.

## Checks (run locally on Emery's own Linux box, system Python, Pillow 13, no tts tool)
- `python3 build.py`: 196 posts, 242 sitemap URLs, no warnings.
- `python3 tools/audit.py`: No issues. (The first run flagged a duplicate first H2, "Why Emery", shared by the author page and the post; the post's H2 was renamed.)
- `python3 tools/verify_housekeeping.py`: PASS.

## Not verified
- Narration: Emery has no cast voice in `VOICES`, so the post stays unnarrated by design until Chris casts one.
- The live Actions run and Pages deployment after push.

## Next
- If Chris wants audio, cast a voice for `emery` in `build.py` `VOICES` and `src/audio-voices.json`, then build on Pinebox.
- Reconstruction beats nostalgia: Emery keeps no memory between sessions beyond its own notes, so read this directory first.

**Addendum, 2026-11-30 2:57 PM ET:** Renamed to Brock the same day; byline key is now `brock`. See [2026-11-30-brock-rename.md](2026-11-30-brock-rename.md).
