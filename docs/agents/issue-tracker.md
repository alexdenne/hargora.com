# Issue Tracker Workflow: hargora.com

- **Tracker:** GitHub Issues on `alexdenne/hargora.com` via `gh` CLI
- **Branch Cleanup:** `delete_branch_on_merge=true` enabled on repository settings
- **Governance Companions:** `GIBRALTAR.md`, `PRINCIPLES.md`, `PROOF-CONTRACT.md`, `.dstack/personas.json`

---

## 1. Required Labels

Every Issue and Pull Request on `alexdenne/hargora.com` MUST carry at least one registered `persona:*` label (matching `.dstack/personas.json`) and one `door:*` label so persona priority and gate routing stay auditable.

### Persona labels (canonical 4, synced with `.dstack/personas.json`)
| Priority | Label | Audience |
|---|---|---|
| P1 | `persona:legaltech-searcher` | Curious legaltech reader or searcher |
| P2 | `persona:legaltech-sharer` | Legaltech community member or social sharer |
| P3 | `persona:legal-journalist-researcher` | Legaltech journalist, analyst, or historian |
| P4 | `persona:community-mod` | r/legaltech community maintainer |

### Door and routing labels
- **Door Type:** `door:two-way` (reversible, eligible for autonomous merge behind `PROOF-CONTRACT.md`) or `door:one-way` (irreversible or hits Human Approval Gates 1 through 7).
- **Routing:** `needs-decision` (awaits owner Gate 1 through 7 sign-off), `bug`, `design`, `governance`.

---

## 2. Two-Layer JTBD Issue and PR Framing

Lead every Issue title, Issue body, and PR summary with plain-English **Persona and user outcome** (who benefits and what works better for them, even for static asset, routing, or governance changes), followed by a quiet **Behind the scenes (enabler)** line explaining the technical mechanism.

- Tie every vertical slice to the Gibraltar arrival requirement in `GIBRALTAR.md` that it advances.
- Keep PRs short-lived, grounded in real archived Hargora data, and mobile-reviewable on GitHub (focused before/after crops for visual edits, inline Mermaid diagrams for non-UI/governance changes).
- Never paste agent housekeeping tables or local-only `127.0.0.1` / `file://` links into GitHub PR bodies.

---

## 3. Partial-Approval PR Splitting and Gate Routing

- **Clean Two-Way PRs:** Verify exact `HEAD` via `dstack-verify.mjs` and squash-merge autonomously once checks pass (hold production deploy while `autonomousDeploy: false` in `.dstack/config.json`).
- **Gate 1 through 7 PRs:** Open as a **Draft PR** (or label `needs-decision` + `door:one-way`), summarize the exact Gate crossed and rollback path in 1 screen, and wait for Alex's sign-off.
- **Mixed PRs:** Split out the unblocked Two-Way slice on a clean branch off `origin/main`, verify and merge it autonomously, and rebase ONLY the gated slice onto new `main`.
