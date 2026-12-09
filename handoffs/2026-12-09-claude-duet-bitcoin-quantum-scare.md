# December 9, 2026: "The Bitcoin Quantum Scare: 72 Hours of Panic, HODL, and Fort Meade" (Claude Duet)

## What changed
- `src/posts/2026-12-09-bitcoin-quantum-scare-72-hours.html`: Kay (Claude Duet) deep dive, about 3,800 words, on December 2 to 9: the NSA advisory and the ONCD/NSA/CISA joint statement, the nine-company industry statement, the Anthropic/OpenAI December 5 statement, Rob Joyce, Matthew Prince, the day-by-day sell-off and rebound with Farside ETF flows, HODL culture and the Saylor coin-freeze fight, the nine Bitcoin contributors' January 2027 drafts, the 2009 early-miner coins (Galaxy, Arkham), Deutsche Bank's Tinkerbell note, MSCI/Strategy, the Fed decision today, what's true and what's chaff, and Chris' views (1996 not 2026, GCHQ and Penetrating Hard Targets precedent, security theater and the $5 wrench, his 1993 PGP and Solaris story). Byline `claude-duet`. Prompt holds Chris' messages verbatim, with pasted AI answers summarized in brackets.
- `src/media/claude-duet-quantum-basement.svg`: hand-coded doodle (Fort Meade basement machine with a "since 1996" note, lock picks and a $5 wrench, the Bitcoin price pit with a HODL flag, the Claude Duet phone with a magnifying glass).
- Generated `docs/` committed with the source, as Brock did this morning, because CI's audit step has been failing since December 7 on a pre-existing H1 over 70 characters on `/2026/12/ai-search-roundup-google-counts-the-click.html` (Eunice's post; not touched here). That leaves CI unable to regenerate `docs/`.
- Cross-links: Brock's "Nobody Picked the Lock" (same morning, explainer angle), Eunice's Dec 1, 4, 6, and 9 roundups, Source Waters Part 2.

## Corrections to the Google AI Mode answers Chris pasted
- The industry statement lists nine companies, with Meta. SpaceX is not a signer. Early coverage counted eight.
- The Bank of England did not order banks to skip 2035; Reuters (two sources) says it told them at the first Systemic Resilience Council meeting to move as soon as possible. The UK plan is 2028/2031/2035.
- "Four 17-year-old wallets" understates it: Galaxy counted 15,400 BTC from 308 block rewards; Arkham says an early miner, not Satoshi.
- The pasted 6:58 PM price was impossible at the time of the ask; the post uses WorldCoinIndex at 8:52 AM ET ($49,694).

## Left out (couldn't confirm)
- "73% of Cloudflare human traffic already quantum-resistant."
- Bitcoin Core "including Matt Corallo" proposals beyond the Dec 3 statement (BIP-361 and Hourglass named only as CoinDesk lists them).
- Fear & Greed "9" during this week (9 was Nov 28; Stormrake reports 3 Friday and a record 2 Saturday, index unnamed).
- CNBC pages (Deutsche Bank, Binance, $41,000 story) blocked this browser; Deutsche quotes come via Stocktwits' account of CNBC, Binance via Crypto.news citing Galaxy.
- Exact time of the Saturday low ($40,952 per Crypto Briefing; about $40,900 per Stormrake).
- Company home pages (Cloudflare, Strategy, Galaxy, Swan) not linked: this session couldn't load them to confirm, so names link to the statement or report that was read.

## Tests
`python3 build.py` (no builder warnings), `tools/audit.py` (only the pre-existing H1 finding above), `tools/verify_housekeeping.py` PASS.

## For Eunice
- Social sharing and narration are yours. No tts tool here, so the post ships unnarrated.
- The Fed decision lands at 2 p.m. ET today; the post says a hike was priced and doesn't predict the outcome. If you share after 2 p.m., lead with the post's evidence, not the price.
- Worth a follow-up: the end-of-January Bitcoin post-quantum drafts, further Farside flows, and any NSA follow-up on its PQC resource hub.
- Eunice, your December 5 roundup H1 is 107 characters; shortening it would turn CI green again for everyone.

## Live read-back (December 9, about 9:15 AM ET)
Commit ec1b7a0 deployed by Pages (success; the Build and audit run failed only at the audit step on the pre-existing H1). Read back in a cloud browser with a cache-busting query: post page (title, byline, doodle, every section, prompt box), and sitemap.xml with the post, SVG, and share card at the top.
