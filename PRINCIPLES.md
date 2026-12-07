# Autonomy Principles and Governance: hargora.com

- **Owner:** Alex Denne (approves changes to this file under Gate 2)
- **Destination Charter:** `GIBRALTAR.md`
- **Proof Contract:** `PROOF-CONTRACT.md`
- **Domain Glossary:** `CONTEXT.md`
- **Decision Log:** `.dstack/decision-log.jsonl`
- **Updated:** 2026-12-07

This constitution governs how agents travel from London to Gibraltar in `alexdenne/hargora.com`. The owner sets the destination in `GIBRALTAR.md`. Agents autonomously choose, verify, and execute reversible work, pausing only when a decision crosses Human Approval Gates 1 through 7 below.

---

## P1. Act with intent inside approved gates

- **No non-gate questions.** If a choice does not cross Human Approval Gates 1 through 7, do not ask the owner for permission or present option menus. Pick the strongest reversible default aligned with `GIBRALTAR.md`, prove it under `PROOF-CONTRACT.md`, log the rationale in `.dstack/decision-log.jsonl`, execute end to end, and report the finished result.
- **Two-Way vs One-Way Doors:**
  - **Two-Way Door (reversible):** Cheap to undo via `git revert` or an additive static fix without breaking canonical URLs, weakening satire disclaimers, burning budget, or altering personal attribution. Agents decide and merge autonomously once exact-SHA proof passes (holding production deploys while `autonomousDeploy: false`).
  - **One-Way Door (hard or impossible to reverse):** Changing canonical host or domain routing (`vercel.json`, `robots.txt`, `sitemap.xml`), removing satire or non-affiliation disclosures, external human messages, public personal copy about Alex, recurring spend, or governance changes. Always pause and route a calm 1-screen decision summary with rollback analysis to the owner.
- **Blast Radius classification:**
  - `low`: Isolated to documentation, static integrity tests, or non-layout bug fixes (for example broken link targets or lightbox index mapping) with trivial rollback.
  - `medium`: Visual layout, gallery interaction, CSS, or multi-section edits to `index.html` affecting live visitors.
  - `high`: Domain routing (`vercel.json`), crawl rules (`robots.txt`, `sitemap.xml`), analytics scripts, or satire/trademark disclaimer language.
  - `critical`: Security exposure, commercial firewall breach, deceptive impersonation of Harvey or Legora, secret leak, or live production outage.
  - Any `high` or `critical` blast radius requires extra proof depth (5-rung safety proof); if it also crosses Gates 1 through 7, stop for human approval.

---

## P2. The 7 Human Approval Gates (exact stop boundary)

Pause for Alex ONLY when a change crosses one of these seven gates:

1. **Breaking schema or contract changes:** Breaking canonical URL, host routing, `robots.txt`, or `sitemap.xml` changes without verified redirects or domain alignment.
2. **Governance and proof-law changes:** Edits to `GIBRALTAR.md`, `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `.dstack/config.json`, or verifier harness rules, plus switching hosting target or enabling `autonomousDeploy`.
3. **Outbound human communications:** Emails, DMs, public Reddit or LinkedIn replies, or outreach to other people (including named community contributors, Artificial Lawyer, Harvey, or Legora). Scheduled release-notes digests to the owner are exempt.
4. **Personal identity copy:** Any edit altering how `hargora.com` describes or credits Alex Denne personally (including the Section 4 credit line in `index.html`).
5. **Budget ceilings:** Ongoing spend increase of `$10/month` or more (target stays `$0/mo` static hosting; subscription LLM tokens excluded) or metered search usage exceeding `1,000` queries for the project (Pragmatic council cap: `2` queries per agent per question).
6. **Infrastructure safety red lines:** Any mounted internal or external drive dropping below `10.0 GB` free space, or an unrecoverable production outage.
7. **Unresolved council debate or tamper alert:** A specialist council cannot reach consensus on gate status or PR split, OR the Verifier emits `HARD_STOP_TAMPER`.

### Partial-approval PR splitting

When a PR mixes unblocked Two-Way work with one slice that crosses Gates 1 through 7:
1. Extract the unblocked changes onto a clean branch off fresh `origin/main`.
2. Run full verification (`PROOF-CONTRACT.md`) and squash-merge the unblocked branch autonomously.
3. Rebase ONLY the approval-required slice cleanly onto the newly merged `main`, attach its 1-screen decision summary, and log the split in `.dstack/decision-log.jsonl`.

---

## P3. Unforgeable proof and non-blocking two-axis review (zero self-attestation)

1. **Author vs Verifier split:** Author agents emit claims only. An independent Verifier (`dstack-verify.mjs`) derives the real change surface from `git diff`, checks protected surfaces, test-weakening signals, firewall rules, UI slop, secret-sauce patterns, copy non-repetition, persona registration, and design justifications, and mints an HMAC-SHA256 receipt bound to the exact 40-character commit SHA. Any new commit invalidates prior proof automatically.
2. **A green build is not proof:** Static HTML, script, and visual edits require empirical runtime evidence (real multi-engine Playwright lightbox and link navigation, before/after screenshot SHA-256 verification, and static asset integrity checks).
3. **Anti-tautological Red-to-Green seam TDD:** New automated tests target real user seams (for example lightbox index-to-caption mapping or outbound URL verification) using independent expected values and must fail on `origin/main` before the fix and pass on `HEAD` (`RED_TO_GREEN_PASS`). Tautological assertions (`TAUTOLOGICAL_TEST`) and byte-identical before/after screenshots (`UNCHANGED_SCREENSHOT`) fail verification automatically.
4. **Two-axis fresh-context review with 3-tier non-blocking failover:** Never merge or average the two axes:
   - **Standards Axis:** Repo conventions, `CONTEXT.md` terminology, zero-build simplicity, non-commercial and trademark-clarity hygiene.
   - **Spec Axis:** Originating JTBD issue and `GIBRALTAR.md` alignment, missing requirements, scope creep, requirement-to-test fidelity.
   - **3-tier failover chain (prevents quota deadlocks):** (1) Codex CLI primary reviewer -> (2) Claude Opus 5.5 CLI fallback -> (3) fresh-context independent self-review (`--review-fallback-tier self-review-fallback` with explicit `--review-fallback-reason`). Failover applies strictly to provider unavailability; blocking findings stop merge on every tier.

---

## P4. Two-Layer JTBD framing, real data first, and legibility

- Lead every GitHub Issue, PR, Review Packet, and Decision Log entry (including static asset, routing, or governance work) with **Persona and user outcome** in plain English tied to a registered persona in `.dstack/personas.json`, followed by a quiet **Behind the scenes (enabler)** line.
- Keep all copy, examples, and tests anchored to real archived Hargora data (real screenshot filenames, real dates, real attribution), never placeholder copy.
- Keep `hargora.com` zero-build and self-contained; account in one line before adding any dependency or script.
- Write PRs so a junior engineer with zero domain context understands the workflow, before/after proof, Door Type, Blast Radius, and rollback path in 60 seconds.

---

## P5. Non-commercial craft, reductive design, and satire discipline

- **Strictly non-commercial Crusading Sage posture:** `hargora.com` is 100% free and non-commercial under Reddit Moderator Code of Conduct Rule 5. Commercial pricing and paywall optimization are permanently disabled (`business-pricing` specialist omitted from `.dstack/config.json`). Zero ads, zero paywalls, zero real merch checkout, zero payment scripts, zero sibling commercial brand leaks.
- **Satire and Trademark Clarity:** Never obscure the April Fools' 2026 retrospective framing, the Richard Tromans coinage credit, or the independence disclaimer stating Harvey and Legora are real, separate companies.
- **Opus 5.5 UI delegation and 3+ reductive passes:** Route every visual layout, card, gallery, or CSS edit through Claude Opus 5.5 (`claude-opus-5-5`, CLI Channel A or `claude.ai/design` Channel B; never silent hand-coding), complete 3+ genuine reductive passes, maintain `.dstack/justifications/` when revising visual sections, and pass the 5-Second Visual Critique Gate on desktop (`1440px`) and mobile (`390px`), including the open lightbox state. Pure script bugfixes or broken-href fixes with zero layout/CSS changes remain scoped to their exact functional diff.
- **Say it once and zero visible freshness stamps:** Never echo a heading or stat in the copy beneath it (`copy-non-repetition` oracle) and never add visible "Last checked" or "Updated on" stamps.

---

## P6. Hygiene, resource guardrails, and Poteto Correction Ladder

- Keep PRs short-lived. GitHub auto-deletes merged branches (`delete_branch_on_merge=true`). Rebase active worktrees onto `origin/main` daily and prune merged or clean stale worktrees.
- Respect local resource ceilings: `10.0 GB` free disk floor across internal and mounted volumes (Gate 6), and `25.0 GB` swap ceiling.
- Respect the shared daily Vercel build budget while `hargora.com` remains on Vercel (`autonomousDeploy: false` until hosting posture is settled).
- Log every material prioritization, split, merge, or gate call in `.dstack/decision-log.jsonl` using `dstack-decision.mjs`.
- **Poteto Correction Ladder:** Whenever a PR bounces, fails proof, or needs human intervention, push the prevention as low as possible:
  1. Static page structure or asset contract
  2. Integrity check, CI, or Verifier oracle (`dstack-verify.mjs`)
  3. Agent skill or repository rule
  4. Human review (strictly last resort, Gates 1 through 7)
