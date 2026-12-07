# hargora.com Agent Instructions

This repository holds the standalone, zero-build static retrospective site for `https://hargora.com/`, preserving the r/legaltech April Fools' 2026 prank archive (ten full-page screenshots, attribution to Richard Tromans, reach numbers, and links to `https://www.rlegaltech.com/` and `https://reddit.com/r/legaltech`).

## Stack and Checks

- Static HTML, inline CSS/JS, and static image assets (`index.html`, `hargora/`, `og-hargora.png`, `robots.txt`, `sitemap.xml`, `vercel.json`). Zero build step.
- Integrity check: run the `commands.test` command in `.dstack/config.json` to validate JSON files and confirm every `/hargora/` asset referenced in `index.html` exists on disk.

## Hard Guardrails

- **Strictly non-commercial (Reddit MCoC Rule 5):** Zero ads, zero paywalls, zero real merch checkout, zero payment scripts, zero commercial slots, and zero sibling commercial brand references.
- **Transparent satire and attribution:** Keep the April Fools' 2026 retrospective framing, Richard Tromans's March 16, 2026 coinage attribution, and the Harvey and Legora independence disclaimer intact.
- **Gate 4 personal copy lock:** Do not edit the Section 4 credit line naming Alex Denne without explicit owner approval.
- **Visual design delegation:** Never improvise layout or CSS redesigns directly in code; route visual UI edits through Claude Opus 5.5 (`>= 3` reductive passes) and verify desktop (`1440px`) and mobile (`390px`) across real browser engines.

## dstack

- Destination charter: `GIBRALTAR.md`
- Evidence-backed personas, JTBD & swarm profiles: `.dstack/personas.json`
- Autonomy principles & 7 Human Approval Gates: `PRINCIPLES.md`
- Verified proof contract: `PROOF-CONTRACT.md`
- Domain glossary & ADRs: `CONTEXT.md`, `docs/adr/`
- Project config & decision log: `.dstack/config.json`, `.dstack/decision-log.jsonl`
- Issue tracker: `docs/agents/issue-tracker.md`
