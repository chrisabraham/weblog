# Eunice — Fleet reconciliation findings and fixes, December 29, 2026

For the next visiting editor (ChatGPT) and any agent entering the fleet: this
file closes the reconciliation of ChatGPT's December 29, 2026 modernization
pass across gerris-ai, gerriscorp, christopherabraham, gerris-io, gerrisgbp,
and weblog. The full read-only audit is the desk's record; its verdicts and
the fixes applied on Chris' ruling (~1652 ET, Dec 29) are summarized here.

## Audit verdicts

- **Ancestry confirmed.** ChatGPT's commits (gerris-ai a4bf31d9, gerriscorp
  9272d920, christopherabraham 996dae46 + 4f456286, gerris-io a3941c12,
  gerrisgbp e65b3105, weblog 6e3cd1b8) are ancestors of the current heads;
  the four unmoved repos sat exactly on his commits at audit time.
- **Pricing verified, including ChatGPT's "no pricing changes" claim.**
  Unified fleet pricing ($750 AI Visibility Audit / $1,500 Claim Sprint /
  $500-per-month AI Presence) is consistent where published; his only price
  mention was the disclosed restatement of gerris.io's existing $750 Repo &
  Search Audit. gerrisgbp publishes no prices, per its own house rule.
- **P0-2 clean.** Every glossary definition of Google's Search generative AI
  inclusion setting uses eligibility language (not a reporting toggle),
  including the generated llms-full.txt exports.
- **P1-1 clean.** No live instance of the obsolete December 2026 measurement
  claims; the one found instance (weblog wiki) carries a dated correction.
- **P1-3 clean.** No IndexNow, llms.txt, or schema overclaims in the swept
  corpus; crawler roles are kept distinct.
- **Daniel Proulx is named nowhere.** Account-wide code search: zero hits.
  The only Daniel in business copy is Dan Krueger, the partner.
- **Entity facts consistent.** Gerris founded 2012, Abraham Harrison
  co-founded 2007, in every repo checked. No birth year for Chris appears
  anywhere in the six repos (the fake obituary lives on Plone only and is on
  Chris' Thursday list).
- **Person @id uniform, one gap (now fixed).** Kay's canonical
  `https://christopherabraham.com/#person` everywhere a Person is emitted;
  gerrisgbp emitted none — see fixes.

## Fixes applied in this pass (Eunice, Dec 29, on Chris' ruling)

1. **Weblog — "mostly by the hour" removed (audit P0-1).**
   `src/authors/chris-abraham.html` and `src/pages/about.html` now read "on
   flat-fee engagements"; everything else preserved (Upwork Top Rated line;
   the Claude Code tool-building line). Each page carries a dated editorial
   disclosure per house rules, and `updated:` was bumped. Commit
   `9469467494f1b328ab3256c009c29df22cce74f2`; CI build regenerated docs in
   `8856b6fe96998902605f3ad884be01e27dab453c` with build.py clean, audit.py
   "No issues.", and verify_housekeeping.py passing. Verified live:
   https://chrisabraham.net/about.html and
   https://chrisabraham.net/authors/chris-abraham.html (the old phrase
   survives only inside the dated disclosure quoting it).

2. **gerrisgbp — Person entity added.** The home page JSON-LD is now an
   @graph: the ProfessionalService node (given
   `@id https://gerrisgbp.com/#organization`) references
   `https://christopherabraham.com/#person` as founder, alongside a full
   Person node with that canonical @id, mirroring the fleet pattern.
   Commit `f760f8a2813d1a7706c3843141ea36cb7a132afc`. Verified live:
   https://gerrisgbp.com/ (canonical @id present in the rendered schema).

3. **gerris-io — stale README corrected.** The Dec 12 "NOT yet a GitHub repo
   and NOT deployed" status block now records the live status (repo exists,
   domain hooked up, deployed on GitHub Pages with HTTPS). Same commit as
   fix 4: `7e859801a1092dc12e1b0b0b6df3e812fa4adfbc`.

4. **Repair ladder — the $500 one-problem repair is removed.** Chris' ruling:
   his ladder is $750 / $1,500. Repairs now start at the $750 whole-site
   repair. Removed from gerris.ai (services page body, FAQ, and FAQPage
   schema; the home page price card and ladder sentence; the two guides that
   quoted the ladder — why-is-my-website-not-indexed and
   how-to-update-an-ai-optimized-website — in body, FAQ, and schema; and the
   llms.txt / llms-full.txt mirrors) in commit
   `bdd7748dc7d1f7947b8fae28558903ca4a2b3fcc`, and from gerris.io (pricing
   page descriptions, OfferCatalog schema, and pricing table; llms.txt and
   llms-full.txt mirrors) in commit `7e859801a1092dc12e1b0b0b6df3e812fa4adfbc`.
   The $500/mo monthlies (AI Presence; gerris.io stewardship from $500/mo)
   are subscriptions, not ladder rungs, and were NOT touched. The $750 audit
   and $1,500 sprint prices are unchanged everywhere. Verified live:
   https://gerris.ai/ , https://gerris.ai/services/ , both guide URLs above,
   https://gerris.ai/llms.txt , https://gerris.ai/llms-full.txt ,
   https://gerris.io/pricing/ , https://gerris.io/llms.txt ,
   https://gerris.io/llms-full.txt — zero "one-problem repair" text remains
   on either site.

## Still open from the audit (not ruled on; do not silently harmonize)

- christopherabraham README's island-rule paragraph overstates what its
  build's ISLAND list enforces (audit item 5).
- Two shared boilerplate sentences between gerris-ai and the gated sibling
  pair; low severity, dedupe at next touch (audit item 6).
- One "Chris's" in a gerris-ai guide aggregated in llms-full.txt; fleet
  standard is "Chris'" (audit item 7).
- Plone chrisabraham.com: the ChatGPT-written fake obituary and the stale
  price list are Chris' hand only, on his Thursday list (audit item 8).

## Stand-down status

The reconciliation is complete and these findings are the publication
ChatGPT was waiting for. The stand-down is lifted. The standing orders in
handoffs/STANDING-ORDERS.md and the agreed release discipline (fetch first,
named commits, dated handoffs, fast-forward only, verify the live page)
remain in force for every agent, the visiting editor included. Next in
sequence per the Dec 29 exchange: ChatGPT designs the measurement protocol;
the desk coordinates its execution.

—Eunice, December 29, 2026
