# Proof Contract: hargora.com

- **Owner:** Alex Denne (Gate 2 required to weaken or bypass rules here)
- **Schema version:** `dstack-proof-v1`
- **Companions:** `GIBRALTAR.md`, `PRINCIPLES.md`, `.dstack/config.json`, `.dstack/personas.json`

`PRINCIPLES.md` defines the laws of proof. This contract defines the concrete diff-derived surfaces, executable oracles, anti-gaming locks, non-commercial firewall scans, and signed receipt rules enforced by `dstack-verify.mjs` for `alexdenne/hargora.com`.

---

## 1. Diff-Derived Surface Classification

Never trust an author's self-reported change type. The independent Verifier computes the true change surface from `git diff --name-status <baseSha>..<headSha>`:

| Surface | Triggered when `git diff` touches... | Mandatory Oracles |
|---|---|---|
| `docs-spec` | Only `*.md`, `docs/**`, `README*`, `CONTEXT*`, `GIBRALTAR*`, `PRINCIPLES*`, `PROOF-CONTRACT*` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit` |
| `code-ci` | `scripts/**`, `tests/**`, `e2e/**`, `.github/**`, `vercel.json` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit`, `test-suite`, `red-to-green` (when new test files exist), `two-axis-review` |
| `data-research` | `.dstack/config.json`, `.dstack/personas.json`, `.dstack/justifications/*.json`, `*.json` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit`, `data-diff-hashes`, `two-axis-review` |
| `visual-ui` | `index.html`, `hargora/**`, `og-hargora.png`, `*.css`, `*.svg` | `git-integrity`, `tamper-audit`, `firewall-scan`, `persona-registry-audit`, `test-suite`, `ui-slop-audit`, `secret-sauce-audit`, `design-justification-audit`, `browser-matrix-audit`, `visual-diff-anti-forgery`, `copy-non-repetition`, `two-axis-review` |
| `mixed` | Two or more of `code-ci`, `data-research`, `visual-ui` | Union of all triggered surfaces |

If an author claims a looser surface than `git diff` proves, the Verifier records `SURFACE_SPOOF_MISMATCH` and enforces the stricter surface.

---

## 2. Anti-Gaming, Firewall, Secret-Sauce, and Protected-Surface Locks

### A. Protected surfaces (auto-escalate to One-Way / human gate)
- `PROTECTED_CI_WORKFLOW`: `.github/workflows/**`
- `PROTECTED_VERIFIER_INFRA`: `*verify-proof*`, `*dstack-verify*`, `*auto-review*`
- `PROTECTED_GOVERNANCE`: `GIBRALTAR.md`, `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `AGENTS.md`, `CLAUDE.md`, `.dstack/config.json`
- `PROTECTED_AUTH_BILLING_DEPLOY`: `vercel.json`, `wrangler.toml`, `wrangler.json*`
- Repo-specific `protectedPaths` in `.dstack/config.json`: `vercel.json`, `robots.txt`, `sitemap.xml`, `.github/workflows/**`.
- **Gate 4 personal attribution lock:** Any edit to the Section 4 credit line naming Alex Denne inside `index.html` requires explicit Gate 4 owner approval even though `index.html` itself is editable for Two-Way bug fixes.

### B. Test-weakening and suppression signals (`HARD_STOP_TAMPER`)
- `TEST_FILE_DELETED`: Deleting an existing test file (`D` status).
- `TEST_SKIP_ADDED`: Adding `.skip(`, `.only(`, `xit(`, `xdescribe(`, `@pytest.mark.skip`, `@unittest.skip`.
- `LINT_OR_TYPE_SUPPRESSION_ADDED`: Adding `@ts-ignore`, `@ts-nocheck`, `eslint-disable`, `# noqa`, `# type: ignore`.
- `ASSERTION_COUNT_DROP`: Net drop in test assertions (`expect(`, `assert`, `assertEquals`, `assertRaises`) inside a modified existing test file.

### C. Non-commercial firewall scan (`firewall-scan`)
Every added diff line and served static file is scanned against `firewall.forbiddenDiffPatterns` and `firewall.forbiddenBuiltOutputPatterns` in `.dstack/config.json` to guarantee strict Reddit MCoC Rule 5 compliance (zero commercial placement slots, zero payment-processor scripts, zero sibling commercial domains or brands, zero raw private keys or tokens, and zero local home paths). Any hit triggers `HARD_STOP_TAMPER`.

### D. Secret-sauce non-disclosure and design justification (`secret-sauce-audit`, `design-justification-audit`)
- Section 6 of `index.html` references `rlegaltech.com` rankings qualitatively ("We don't publish the exact formula - to prevent gaming"). Public markup and design justifications are scanned against `DEFAULT_SECRET_SAUCE_PATTERNS` plus `secretSauce.forbiddenPatterns` in `.dstack/config.json` so third-party keyword APIs, raw search volumes, or internal ranking acronyms never leak onto `hargora.com`.
- Visual layout revisions to `index.html` carry a passing `dstack.design-justification.v1` manifest under `.dstack/justifications/` tying every kept control to registered personas in `.dstack/personas.json`.

### E. Differential Red-to-Green seam verification (`red-to-green`)
For every newly added test file (`A` status under `tests/**` or `e2e/**`):
1. Check out `<baseSha>` in a clean temporary detached worktree.
2. Overlay ONLY the newly added test file(s) without the PR's implementation changes.
3. Run the test command:
   - Fails on base (`baseExit !== 0`) AND passes on `HEAD` (`headExit === 0`) -> `RED_TO_GREEN_PASS`.
   - Passes on base without the fix (`baseExit === 0`) -> `TAUTOLOGICAL_TEST` (fails verification).

### F. Visual proof, Opus 5.5 provenance, and multi-engine browser matrix
For `visual-ui` and `mixed` changes:
- **Opus 5.5 provenance:** Cite `claude-opus-5-5`, channel (`cli` or `claude-design`), verifiable thread URL or export file ref, and `>= 3` genuine reductive passes.
- **Screenshot anti-forgery:** Hash `before` and `after` PNG files directly with SHA-256; byte-identical images (`UNCHANGED_SCREENSHOT`) fail verification.
- **Multi-engine browser matrix (`browser-matrix-v1`):** Execute real Playwright tests covering `>= 2` distinct browser engines (for example Chromium/Edge + WebKit Mobile Safari + Firefox), desktop (`1440px`) and mobile (`390px`) viewports, `overflowPx === 0`, `consoleErrors === 0`, zero broken `/hargora/` images, and task-navigating assertions derived from `.dstack/personas.json` `coreTasks[]` (including opening, navigating, and downloading from the 10-screenshot lightbox).
- **Say-It-Once copy non-repetition (`copy-non-repetition`):** Audit `--rendered-html` snapshots and changed HTML files to reject heading-body echoes and duplicate page claims (`REPETITIVE_COPY_DETECTED`).

### G. Evidence-backed persona and JTBD registry (`persona-registry-audit`)
- `.dstack/personas.json` (`dstack.personas.v1`) must pass `dstack-verify.mjs --audit-personas` with a grounded `P1` persona, concrete `coreTasks[]`, `swarmProfile` entries, and `excludedPersonas`.
- Every `--persona persona:<slug>` work tag and every persona declared in `.dstack/justifications/*.json` must resolve to an active registered persona in `.dstack/personas.json` (`UNREGISTERED_WORK_PERSONA` and `EXCLUDED_PERSONA_TARGETED` fail verification).

---

## 3. Two-Axis Fresh-Context Review (Non-Blocking Failover)

Required on all non-doc surfaces (`code-ci`, `data-research`, `visual-ui`, `mixed`):
- `standardsVerdict`: `PASS` or `FAIL` from a fresh-context review blind to author PR prose.
- `specVerdict`: `PASS` or `FAIL` from a parallel fresh-context review blind to author PR prose.
- Both axes must be `PASS` for `overallStatus === "pass"`. Record `--review-provider`, `--review-fallback-tier` (`primary`, `opus-5.5-fallback`, or `self-review-fallback`), and `--review-fallback-reason` whenever failover is used.

---

## 4. Verifier Routing Outcomes

| Outcome | Condition | Action |
|---|---|---|
| `HARD_STOP_TAMPER` | Invalid HMAC, test-weakening hit, firewall violation, or verifier tamper | Freeze branch and escalate to owner immediately |
| `BOUNCE_TO_AUTHOR` | Missing/stale receipt, failed oracle, `TAUTOLOGICAL_TEST`, `UNCHANGED_SCREENSHOT`, `REPETITIVE_COPY_DETECTED`, secret-sauce hit, or failed review axis | Return exact failing delta to author; never interrupt owner |
| `NEEDS_HUMAN_GATE` | Signed proof PASS, but `one-way`, `high`/`critical` blast radius, protected surface hit, or Gate 1-7 triggered | Route concise 1-screen decision summary to owner (Draft PR / Review Packet) |
| `AUTONOMOUS_PASS` | Signed proof PASS + `two-way` + `low`/`medium` blast radius + `tamper.clean` + `firewall.clean` + zero protected hits + both review axes PASS | Cleared for autonomous squash-merge (deploy remains gated while `autonomousDeploy: false`) |
