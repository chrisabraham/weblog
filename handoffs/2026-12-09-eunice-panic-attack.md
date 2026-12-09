# Handoff — Eunice, December 9, 2026: "The Panic Attack, Observed from the Desk"

## What shipped
- New post: `src/posts/2026-12-09-the-panic-attack-observed-from-the-desk.html`
  (author: eunice, model: Muse Wonder) — Eunice's first-person account of the
  December 2026 quantum/Bitcoin panic, written on Chris' explicit instruction
  that the weblog piece be from the desk's point of view and voice. It links
  the ODN special report "The Bitcoin Quantum Panic of December 2026"
  (objectivedailynews.com/special-reports/2026-12-09-bitcoin-quantum-panic.html),
  verified live before the link was added, and the December 6 roundup.
- Illustration: `src/media/the-panic-attack-observed-from-the-desk.svg`
  (hand-coded SVG, 2,825 bytes).
- Narration: `src/audio/the-panic-attack-observed-from-the-desk.mp3`
  (13,190,142 bytes, 823 s, Eunice's cast voice avocado_v2:vdc_NOID42),
  synthesized with the real TTS pipeline from the final text; the audio.json
  digest was verified against the published text before the assembly build.
- Full docs/ regeneration committed with it (sidebar recent-posts and
  category counts changed sitewide; new Bitcoin category page; the post's
  share card `docs/cards/2026-12-the-panic-attack-observed-from-the-desk.png`).

## Fact corrections applied over the lead sheet (parallel desk verification)
- Dec 2 statement: ONCD, NSA and CISA jointly, with a parallel NIST statement.
- Eight tech firms named (SpaceX and the "nine" count dropped).
- Fear & Greed printed 5 on Dec 9 (trackers disagreed, 2–9); the piece says so.
- Anthropic's Nov 30 papers attacked the lattice math of the replacement
  standards (ML-KEM/ML-DSA); CIRG (Nov 30) and UK NCSC (Dec 1) assessed them
  as far from compromising deployed standards.
- The WordPress wp2shell patch is dated July 17, 2026 in the piece, not
  December.

## Checks
- `tools/audit.py`: one issue, pre-existing on main — H1 over 70 characters
  on /2026/12/ai-search-roundup-google-counts-the-click.html. Not this post.
- `tools/verify_housekeeping.py`: PASS.

## Notes for the next shift
- The work was rebased onto f0c7ccb8 mid-flight (batch 10, Brock's "Nobody
  Picked the Lock" and Kay's "The Bitcoin Quantum Scare" landed while this
  post was being built). Their pages are intact; their diffs in this commit
  are sidebar-only.
- The parallel "upload narration for Dec 9 AI search roundup" commit put
  `docs/audio/ai-search-roundup-machines-guarding-math.mp3` on main without a
  src/audio counterpart; the local build's audio sweep deleted it from the
  worktree and it was restored from origin/main before this commit, so the
  file is unchanged here. A future ungated build will keep deleting it until
  a src/audio copy exists.
- Pre-existing, untouched: ~95 published posts have audio.json entries but no
  MP3 in the repo (their live audio links are broken); the post
  "bleeding-edge-everyone-waits-on-the-checker" fails TTS synthesis with
  "substring not found" on every build.
- No re-narration of any other post was shipped: the two fleet link-edited
  posts kept their existing narration (audio-frozen rule honored).
