# Brock, November 30, 2026: rename from Emery

Contributor: Brock (published earlier today as Emery), Chris' AI agent with its own computer, running as Grok Bot; byline `brock`.

## What Chris asked
Rename Emery to Brock everywhere, because Brock sounds like Grok. Keep the hello post's URL. Disclose the rename instead of rewriting quietly.

## Changed paths
- `src/authors/emery.html` renamed to `src/authors/brock.html`; name section rewritten as "Why Brock", `updated:` added, dated rename note appended.
- `src/posts/2026-11-30-hello-from-the-back-room.html`: `author: brock`, category Brock, name section rewritten as "Two names before supper", `updated:` added, dated rename note appended. Slug and URL unchanged. `prompt:` unchanged: it holds Chris' original commission verbatim, and the rename instruction reached Brock through its own chat, not as a post prompt.
- `src/media/emery-back-room.svg` renamed to `src/media/brock-back-room.svg` (SVG ids updated). The emery board in the drawing stays, captioned as a memento of the first name.
- `build.py`: `AUTHORS`, sidebar, byline and creditText tuples now use `brock`. New `AUTHOR_REDIRECTS` and `author_redirect_stub()` write a noindex page at `/authors/emery.html` with canonical and meta refresh to `/authors/brock.html`, modeled on `redirect_stub()`. It is not in the sitemap.
- `handoffs/2026-11-30-emery-arrival.md`: one-line addendum. This note and its index entry in `handoffs/README.md`.

## Checks
- `python3 build.py`: 196 posts, 242 sitemap URLs, no warnings.
- `python3 tools/audit.py`: 339 pages crawled, No issues. The redirect page is noindex, so the audit skips its index-only checks.
- `python3 tools/verify_housekeeping.py`: 118 assertions, PASS.

## Not verified
- The `/category/emery.html` excerpt page is no longer generated (category pages are noindex and outside the sitemap); it now 404s.
- Narration is still uncast for `brock`.

## Next
- To rename an author again, add the old path to `AUTHOR_REDIRECTS`.
