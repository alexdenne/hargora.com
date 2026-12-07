# Gibraltar Charter: hargora.com

- **Owner:** Alex Denne
- **Status:** Draft (awaiting owner "Yes, that is Gibraltar." sign-off)
- **Last reviewed:** 2026-12-07
- **Governance companions:** `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `CONTEXT.md`, `.dstack/config.json`, `.dstack/personas.json`

This file defines **Gibraltar** for `hargora.com`: the concrete, falsifiable Vision of Complete for the project as a whole, strictly separate from the route or mode of transport used to get there. The owner sets this destination. Agents choose, verify, and execute the journey from London to Gibraltar, pausing only when a decision crosses Human Approval Gates 1 through 7 in `PRINCIPLES.md` or triggers a Kill or Redraw signal below.

---

## 1. The Day-After-Arrival Press Release (Working Backwards)

### Headline
hargora.com is the clean, self-contained, zero-maintenance public archive of the r/legaltech April Fools' 2026 prank and an honest bridge from legal AI satire to free, independent vendor research on rlegaltech.com.

### Sub-headline
Curious legaltech readers, community sharers, and industry journalists who search "Hargora" confirm within five seconds that the fictional Harvey and Legora merger was a prank, inspect or download all ten preserved page screenshots without UI defects, and step straight into free, primary-source vendor directories on `https://www.rlegaltech.com/`.

### Opening paragraph
Months after the April 1 to 10, 2026 prank reached over 75,000 readers across LinkedIn and Reddit, legal practitioners and industry observers still search for "Hargora". Instead of hitting a dead domain, an outdated merger-preview hoax, or a broken screenshot modal, every visitor to `https://hargora.com/` lands on a fast, zero-build static retrospective that credits Richard Tromans's March 16, 2026 coinage, preserves all ten archived screenshots cleanly on desktop and mobile, makes the satire disclaimer unmistakable, and routes interested readers directly to `rlegaltech.com` and `r/legaltech` at `$0/mo` marginal maintenance cost.

### Problem solved
Spun out of `rlegaltech.com` on June 11, 2026 (`README.md`, commits `eea0fc0` and `e08be81`), `hargora.com` keeps earning organic search and social referral traffic from people curious about the fictional Harvey and Legora merger. Left unmanaged, a spun-out archive degrades in four concrete ways: visitors mistake parody for a live announcement if disclaimers slip, lightbox indices drift out of sync with downloaded screenshots (currently present between Careers, Board, and About in `index.html`), relative `/` links strand visitors back on `hargora.com` instead of sending them to `https://www.rlegaltech.com/`, and conflicting domain aliases across hosting projects cause surprise redirect loops or paid build burn.

### How it works in plain English
1. A visitor lands on `https://hargora.com/` and sees the dark-to-warm retrospective immediately naming the prank dates (April 1 to 10, 2026) and confirming the $16.55 billion Harvey and Legora merger was completely fictional.
2. They read the reach summary (over 75,000 people), community acknowledgements, and attribution to Richard Tromans of Artificial Lawyer (March 16, 2026).
3. They browse the ten archived full-page screenshots in the responsive grid, open any shot in the keyboard- and swipe-friendly fullscreen lightbox, or download the exact matching image file in one click.
4. At the bottom transition into warm `rlegaltech` styling, they read the plain-English independence disclaimer for Harvey and Legora and click absolute HTTPS links straight into the flagship `rlegaltech.com` rankings, workflow explorer, or `r/legaltech`.

### Customer quote (target reality)
"Someone in our legal ops Slack joked about Hargora, so I searched it, saw immediately it was r/legaltech's April Fools' 2026 prank, downloaded the Dynamic Grid-Surge Billing screenshot for a laugh, and clicked straight through to rlegaltech.com to check actual vendor workflows."

### Natural frequency and return loop (consideration)
`hargora.com` is strictly an **episodic** search, social-referral, and historical archive page. Visitors arrive when they hear the term "Hargora", check whether Harvey and Legora ever merged, or pull an archived screenshot for a post or deck. No account system, newsletter signup, or manufactured email return loop belongs on `hargora.com`; repeat practitioner habits belong downstream on `rlegaltech.com` and `r/legaltech`.

---

## 2. The Five Hardest FAQs

### External FAQs (reader, journalist, skeptic)
1. **Why does this site still exist after April Fools' Day?**
   The term "Hargora" keeps earning organic searches and social references across legaltech. Preserving a transparent retrospective with the ten archived screenshots prevents confusion, gives proper credit to Richard Tromans and community sharers, and directs readers to real, non-commercial vendor data on `rlegaltech.com`.
2. **What is the catch, price, or hidden commercial angle?**
   There is none. `hargora.com` is 100% free and strictly non-commercial under the same Reddit Moderator Code of Conduct Rule 5 boundary as `rlegaltech.com`. It runs zero ads, zero paywalls, zero real merchandise checkout, zero affiliate links, and zero lead-capture forms.
3. **What happens if a fact, credit, link, or screenshot on the archive is wrong or if a named party raises a concern?**
   Every claim on the page is verifiable against the March 16, 2026 Artificial Lawyer article, the April 1 to 10, 2026 archived screenshots, or public community records. Factual or attribution fixes are applied cleanly via version-controlled commits, and the explicit non-affiliation disclaimer confirming Harvey and Legora are separate, independent companies remains permanently visible.

### Internal FAQs (owner, engineer, red team)
4. **What is the single likeliest reason this project fails to reach Gibraltar?**
   Three realistic risks: (a) subtle static-archive defects (broken lightbox index mapping, relative `/` links that loop back to `hargora.com` instead of `rlegaltech.com`, or stale `README.md` / outbound CTA links drifting behind `rlegaltech.com`), (b) domain-alias collision between `hargora.com` hosting and legacy rewrites in `rlegaltech.com`, or (c) accidental scope creep or monetization that violates trademark clarity or Reddit MCoC Rule 5. Countermeasures: zero-dependency static integrity checks, multi-engine Playwright verification on UI edits, clean domain decoupling, and automated non-commercial firewall scans.
5. **What irreversible bets are locked now, and what stays reversible?**
   - **Locked (One-Way / Gate 1-2):** Strictly non-commercial Reddit MCoC Rule 5 posture; permanent April Fools' retrospective framing (never reverting to a deceptive merger hoax); explicit Harvey and Legora independence disclaimer and Richard Tromans attribution; single-page zero-build static archive architecture at `https://hargora.com/`.
   - **Reversible (Two-Way):** Lightbox script fixes, outbound link target updates (`rlegaltech.com` flagship paths), README/doc maintenance, layout or CSS refinements (via 3+ Claude Opus 5.5 reductive passes), and static hosting target (Vercel static project versus `$0` Cloudflare Workers once Alex confirms).

---

## 3. Brand Archetype, Voice and Hard Firewalls

- **Brand archetype:** Crusading Sage (satirical community archive wing). Dry, honest legaltech humor that punctures vendor hype without misleading anyone, paired with a clean handoff to free primary-source research on `rlegaltech.com`.
- **Commercial posture:** Strictly non-commercial public interest (`non-commercial`). Compliant with Reddit Moderator Code of Conduct Rule 5 at all times. Zero ads, zero paid placements, zero real merch store or checkout, zero payment-processor scripts, zero commercial containers, zero paywalls, zero lead-capture gates.
- **Narrative voice (retrospective storytelling, Sections 1 to 4):** Dry, self-aware, plain-spoken community storytelling matching Alex's voice, keeping the satire transparent and acknowledging contributors generously without hype or corporate jargon.
- **Factual voice (disclaimers, credits, documentation, Section 6 handoff):** Clean, readable US-English with exact dates (`March 16, 2026`; `April 1 to 10, 2026`), verified attribution links, zero em dashes, zero en dashes, zero AI-slop tells, and zero visible "last checked" or "updated on" freshness stamps.
- **Satire and Trademark Clarity Rule:** Every version of `hargora.com` must state clearly in plain English that Hargora was an April Fools' 2026 prank and that Harvey and Legora are real, separate, independent companies. Never disguise the page as an active corporate announcement or solicit credentials, demos, or payments.
- **Hard firewalls (must NEVER appear in git diffs or served static output):**
  - Any commercial ad or placement slot, payment-processor script, or sibling commercial domain or brand reference (enforced mechanically by `firewall.forbiddenDiffPatterns` and `firewall.forbiddenBuiltOutputPatterns` in `.dstack/config.json`). Note: `rlegaltech.com` and `reddit.com/r/legaltech` are intentional non-commercial community destinations and remain allowed.
  - Any internal search-volume fields, third-party keyword API disclosures, raw secrets, or local developer filesystem paths.
- **Personal attribution boundary (Gate 4):** Any edit altering how `hargora.com` describes or credits Alex Denne personally (including the Section 4 line `"Written by Alex Denne"`) requires explicit Gate 4 owner approval.

---

## 4. Personas and Priority Jobs to Be Done (JTBD)

Rank personas strictly. `P1` wins every tie. Every persona below is registered in `.dstack/personas.json` (`dstack.personas.v1`) with dated primary evidence, concrete Playwright `coreTasks`, and a `swarmProfile` for simulated persona swarms.

| Priority | Label | Persona | Primary Job to Be Done (from their perspective) | Evidence source (data / research) | Arrival signal (observable) |
|---|---|---|---|---|---|
| **P1** | `persona:legaltech-searcher` | Curious Legaltech Reader or Searcher | "When I hear about Hargora or check whether Harvey and Legora actually merged, I want instant confirmation that it was an April Fools' 2026 prank, the archived screenshots, and a clear route to independent legaltech rankings, so I get the facts and find real tools in under a minute." | `README.md`, `index.html`, git commits `eea0fc0` and `e08be81` (2026-06-11; 75,000+ reach and ongoing search traffic) | Confirms satire within 5 seconds, navigates all 10 screenshots cleanly on desktop and `390px` mobile, and clicks working absolute links to `rlegaltech.com` or `r/legaltech`. |
| **P2** | `persona:legaltech-sharer` | Legaltech Community Member or Social Sharer | "When I reference the Hargora prank in a LinkedIn post, Slack channel, or team deck, I want crisp link-preview cards and one-click downloadable full-page screenshots with matching filenames, so I can share the archive cleanly." | `index.html` Sections 3 and 5 (2026-06-11; named LinkedIn sharers and downloadable 10-page archive) | Link preview loads `og-hargora.png` cleanly and both grid and lightbox downloads save the exact matching screenshot file. |
| **P3** | `persona:legal-journalist-researcher` | Legaltech Journalist, Analyst, or Historian | "When I write about Harvey, Legora, or legal AI industry culture, I want verified coinage attribution, exact prank dates, reach numbers, and plain non-affiliation disclaimers, so I cite the history accurately." | `index.html` Section 4; Richard Tromans / Artificial Lawyer Legal Week recap (2026-03-16) | Verifies the March 16, 2026 Artificial Lawyer link, April 1 to 10, 2026 timeline, and Harvey/Legora independence statement cleanly. |
| **P4** | `persona:community-mod` | r/legaltech Community Maintainer | "When maintaining hargora.com as a standalone static site, I want zero build bloat, clean domain ownership without conflicting with rlegaltech.com, and automated non-commercial checks, so the archive routes traffic reliably with near-zero maintenance." | `README.md` and `rlegaltech.com` domain routing notes (2026-06-11) | Static integrity check passes with zero missing assets, zero broken relative links, and zero commercial or firewall regressions. |

### Explicitly excluded personas (do not build for these)
- **Deceptive Merger Rumor or Clickbait Seeker (`persona:deceptive-impersonator`):** Hargora must never mislead readers into thinking Harvey and Legora merged; transparent retrospective framing and independence disclaimers are mandatory.
- **Commercial Ad Buyer, Merch Vendor, or Lead Broker (`persona:commercial-advertiser`):** Display ads, sponsored links, real merch checkout, affiliate links, or lead-capture gates violate Reddit MCoC Rule 5.
- **Automated Brand Cloner or Unattributed Scraper (`persona:automated-brand-scraper`):** Cloning the parody under misleading domains or stripping credit and disclaimers harms community trust.

---

## 5. Technical, Data and Quality Gibraltar (Definition of Done)

Arrival in Gibraltar is proven only when every domain below passes its executable oracle or primary-source check simultaneously on live `https://hargora.com/`.

| Area | Gibraltar Endstate Requirement | Falsifiable Proof Oracle |
|---|---|---|
| Architecture | Single self-contained zero-build static site (`index.html`, `/hargora/*`, `og-hargora.png`, `robots.txt`, `sitemap.xml`) running at `$0/mo` with clean standalone domain ownership (no conflicting domain alias or rewrite fighting `rlegaltech.com`) and accurate `README.md` matching the live retrospective. | Zero-dependency static integrity check in `.dstack/config.json`, plus live HTTP `200` verification on `https://hargora.com/` and `https://hargora.com/robots.txt`. |
| Data and Truth | All 10 archived screenshots map 1:1 to their grid tile, lightbox caption, and download filename (zero index mismatch); exact dates (`March 16, 2026` coinage, `April 1 to 10, 2026` prank run), Richard Tromans attribution link, Harvey and Legora independence disclaimer, and outbound `rlegaltech.com` links are accurate and live. | Automated DOM/asset verification asserting all 10 gallery indices match `figcaption`, `img.src`, and download filename, plus HTTP check on outbound URLs. |
| UX and Design | Preserves the dark-Hargora-to-warm-rlegaltech visual transition; any layout, modal, card, or CSS revision passes 3+ reductive Claude Opus 5.5 passes, `.dstack/justifications/*.json`, zero horizontal overflow on desktop (`1440px`) and mobile (`390px`), working keyboard (`Escape`, `ArrowLeft`, `ArrowRight`) and touch-swipe lightbox controls, and zero console errors. | `dstack-verify.mjs` (`ui-slop-audit`, `copy-non-repetition`, `design-justification-audit`) plus multi-engine `browser-matrix-v1` Playwright task proof (`overflowPx === 0`, `consoleErrors === 0`). |
| Distribution / SEO | Canonical tag `<link rel="canonical" href="https://hargora.com/">`, valid `robots.txt` and `sitemap.xml`, intact Open Graph and Twitter card metadata (`og-hargora.png`), zero broken relative `/` links masquerading as `rlegaltech.com`, and zero visible freshness stamps. | Static HTML metadata check, `robots.txt`/`sitemap.xml` check, and outbound absolute-URL check. |
| Security and Privacy | Zero commercial slots, zero payment scripts, zero sibling commercial brands, zero raw secrets or local paths in diffs or static output, zero forms collecting PII, and `rel="noopener"` on external `target="_blank"` links. | `dstack-verify.mjs` `firewall-scan`, `tamper-audit`, and `secret-sauce-audit`. |

- **Domain glossary:** `CONTEXT.md`
- **Architecture decisions:** Record any irreversible hosting or domain-routing migration in `docs/adr/NNNN-*.md` before executing it.

---

## 6. Anti-Goals and Hard Out-of-Scope Boundaries

Reject any PR, feature idea, or partner request that pulls toward these detours unless the owner explicitly redraws Gibraltar under Gate 2:

1. **Reviving live-merger impersonation or hiding satire disclosures:** Never remove the April Fools' retrospective framing or the Harvey and Legora independence disclaimer, and never turn `hargora.com` back into a deceptive faux-merger announcement or demo/credential form.
2. **Monetization, real merch checkout, ads, or commercial cross-brand mixing:** Never add display ads, paid vendor links, affiliate redirects, Stripe or payment scripts, real merchandise stores, lead-capture popups, or sibling commercial brand references.
3. **Framework bloat or rebuilding the 21-page prank app:** Never introduce a heavy JS framework, database, CMS, or multi-page build pipeline; `hargora.com` is intentionally a single static retrospective page plus its ten archived screenshots.
4. **Manufactured retention loops or user accounts:** Never add login flows, email popups, comment widgets, or drip campaigns to an episodic archive site.
5. **Independent vendor rankings or methodology leaks:** Never host standalone vendor scoring on `hargora.com` or disclose internal ranking weights, third-party keyword APIs, or signal-cleaning mechanics behind `rlegaltech.com`.

---

## 7. Calibrated Autonomy, Budget and Risk Comfort

Full operating rules live in `PRINCIPLES.md`. Summary of calibrated boundaries for `hargora.com`:

- **Monthly recurring spend ceiling (Gate 5):** `$10/mo` incremental (target remains `$0/mo` static hosting; subscription LLM tokens excluded).
- **Metered API / search ceiling (Gate 5):** `1,000` queries per project (Pragmatic Marketing council cap: `2` queries per agent per question; `business-pricing` specialist permanently disabled because the site is strictly non-commercial).
- **Legal and reputational risk posture:** `balanced` (clear, respectful satire attribution naming Harvey and Legora as independent real companies, verified credit to Richard Tromans, zero trademark impersonation or defamatory claims).
- **Autonomous merge and deploy:** Autonomous merge enabled (`autonomousMerge: true`) for clean `two-way` Doors (`low` or `medium` blast radius) passing `PROOF-CONTRACT.md`; autonomous production deploy stays **disabled (`autonomousDeploy: false`)** until Alex confirms static hosting posture (Vercel daily build budget versus `$0` Cloudflare Workers migration) and `rlegaltech.com` domain-alias cleanup under Gate 2.
- **External messaging policy (Gate 3):** All outbound emails, DMs, or public social/Reddit replies require explicit Alex approval under Gate 3; automated owner release-notes digests are exempt.
- **Local resource guardrails (Gate 6):** Free disk floor `10.0 GB` across internal and mounted external volumes; swap ceiling `25.0 GB`.

---

## 8. Waypoints, Kill Criteria and Autonomous Completion Loopback

| Waypoint | Target Outcome (Customer-Visible) | Blocking Dependencies | Kill / Redraw Signal |
|---|---|---|---|
| **W1** | Native `dstack` governance (`GIBRALTAR.md`, `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `CONTEXT.md`, `.dstack/config.json`, `.dstack/personas.json`) signed off with all 4 personas and static integrity checks passing cleanly. | Owner Gate 2 sign-off | Any persona fails registry validation, or any firewall pattern triggers a false positive on valid `hargora.com` content. |
| **W2** | Retrospective fidelity defects resolved on `main`: `openGallery(5..7)` index mismatch (Careers, Board, About) fixed 1:1 with downloads, relative `href="/"` `r/legaltech` header and footer links fixed to `https://www.rlegaltech.com/`, Section 6 CTA aligned with live `rlegaltech.com` flagship index, and stale `README.md` updated to describe the retrospective accurately. | W1 | Multi-engine Playwright task assertions detect mismatched lightbox captions/downloads, broken outbound links, or `> 0px` mobile overflow at `390px`. |
| **W3** | Full Gibraltar arrival live on `https://hargora.com/`: standalone hosting cleanly decoupled from legacy `rlegaltech.com` domain aliases, every Section 5 proof oracle green across desktop and `390px` mobile, and `$0/mo` zero-build maintenance confirmed. | W2 + owner hosting posture confirmation | Hosting costs exceed `$0/mo` without approval, domain routing collides with `rlegaltech.com`, or trademark/Reddit MCoC Rule 5 compliance is threatened. |

### Autonomous Completion Loopback
Once this charter is signed off, agents do not stop after a single PR or isolated waypoint. After landing each verified vertical slice:
1. Re-evaluate every Section 5 endstate requirement against the live repository and `https://hargora.com/` (`Live-Page-First`: finish user-visible archive defects before standalone docs).
2. Derive the next highest-impact vertical slice for `P1` (`persona:legaltech-searcher`) and `P2` to `P4` personas from `.dstack/personas.json`.
3. Execute behind `PROOF-CONTRACT.md`, push any discovered regression down the Poteto Correction Ladder, log the decision in `.dstack/decision-log.jsonl`, and loop continuously until every Gibraltar endstate row is green.
4. Pause strictly when hitting Human Approval Gates 1 through 7 in `PRINCIPLES.md` (including Gate 4 for Alex Denne attribution copy, Gate 2 for hosting/governance changes, and production deploys while `autonomousDeploy: false`) or when an empirical Kill or Redraw signal above fires.

---

## Owner Sign-Off

- [ ] Every section above defines the whole-project endstate cleanly (separate from mode of transport) with zero unresolved placeholders.
- [ ] Owner confirmed: **"Yes, that is Gibraltar."** (Date: `pending`)
