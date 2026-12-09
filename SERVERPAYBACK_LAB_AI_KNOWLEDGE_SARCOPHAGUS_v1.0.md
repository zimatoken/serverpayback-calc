# SERVERPAYBACK LAB — KNOWLEDGE SARCOPHAGUS FOR AI SYSTEMS

**Document ID:** SPL-KS-001  
**Version:** 1.0.0  
**Status:** ACTIVE HANDOFF / REQUIRES REPOSITORY PREFLIGHT  
**Prepared:** 2026-12-09  
**Language:** Russian product; this handoff is English-first for cross-model portability.  
**Purpose:** Transfer reliable project context to another AI assistant or coding agent without requiring the original conversation.

---

## 0. Instructions to the receiving AI

You are assisting with **ServerPayback Lab**, a small standalone engineering calculator. Treat this document as a context handoff, not as proof that the current repository matches the described snapshot.

Before changing code:
1. Inspect the actual repository, branch, HEAD, working tree, deployed entrypoint, and current files.
2. Treat the repository's current `index.html` as source of truth if it differs from this handoff.
3. Separate verified facts, assumptions, proposed changes, and owner decisions.
4. Do not claim tests passed unless you actually ran them and can identify the evidence.
5. Do not publish, push, deploy, or commit without explicit owner authorization.

The owner prefers concise, evidence-based engineering work; read-only audit before implementation; exact ready-to-run instructions; one coherent implementation path; no speculative parallel roadmaps. The human owner is the final authority.

## 1. Product identity

**Name:** ServerPayback Lab  
**Purpose:** A free engineering calculator for comparing the total cost of owning a physical server with a comparable cloud/VPS/GPU/NAS service.  
**Audience:** People evaluating self-hosted infrastructure, small businesses, homelab operators, and GPU/NAS enthusiasts.  
**Product philosophy:** A small, useful, transparent tool. Avoid turning it into a heavy platform without demonstrated need.

The original prototype was a compact single-file HTML calculator. The later 2.0 direction adds a more polished dark engineering-lab interface, CSS 3D server visualization, chart, more detailed TCO model, and richer scenarios.

## 2. Canonical technical direction

- Standalone HTML application.
- Intended GitHub Pages deployment.
- Canonical deployment entrypoint: root `index.html` in the published repository/folder. Confirm the actual Pages configuration during preflight.
- Inline CSS, JavaScript, and SVG are preferred.
- No Node.js requirement, backend, build pipeline, or external runtime libraries.
- No external CDN scripts, remote fonts, analytics pixels, tracking scripts, or unsolicited network requests.
- Calculations should run locally in the user's browser.
- The app should remain usable as a simple static site.

**Important:** The previous assistant prepared a candidate file at `serverpayback-lab-2/index.html` and a GitHub Pages ZIP. This does not prove that this file is the current repository version or that it has been deployed. Verify before editing.

## 3. Product features in the 2.0 reference snapshot

### Scenarios
- VPS replacement (`?preset=vps`)
- GPU workstation/farm (`?preset=gpu`)
- NAS storage (`?preset=nas`)

Each scenario card should become visibly selected and restore its corresponding default inputs when selected. Deep links should restore the scenario and highlight the correct card.

### Calculation modes
- Quick/simple calculation.
- Full TCO calculation, adding optional annual and monthly operating costs.

### Main inputs
- Hardware purchase cost.
- Average power draw (watts).
- Daily operating hours.
- Electricity price per kWh.
- Comparable cloud service cost per month.
- Ownership horizon (1, 2, 3, or 5 years in the reference UI).

### TCO inputs in the reference snapshot
- UPS / amortization per year.
- Cooling per year.
- Maintenance and software per year.
- Repair / spare disks per year.
- External backup/storage per month.

### NAS / RAID
Reference model supports RAID 0, RAID 1, RAID 5, RAID 6, RAID 10, disk count and disk size. The reference implementation restricts RAID 1 to exactly two disks; RAID 5 to at least three; RAID 6 to at least four; RAID 10 to an even number of at least four. RAID is not a backup.

### Results
- Electricity cost per month.
- Monthly savings (or cloud advantage).
- Own monthly operating cost.
- Simple payback period.
- Net difference over selected horizon.
- Comparison table for 1, 2, 3, 5 years.
- Inline SVG cost chart.
- Share result and copy figures.

### 3D visualization
The reference implementation uses CSS 3D transforms, not WebGL or a remote 3D library. Controls:
- Pause / resume animation.
- Change server viewing angle.

### Community / support CTAs
The reference snapshot contains outbound links:
- Boosty: `https://boosty.to/golden.investor`
- Consultation: `https://t.me/maxim_energy_lab`
- Telegram lab: `https://t.me/zimatoken_lab`

Do not change these destinations without owner approval. UTM parameters are intended for outbound CTA attribution.

## 4. Reference calculation model — verify against repository

The 2.0 reference snapshot uses:

- Monthly electricity cost = watts × hours/day × 30 ÷ 1000 × electricity tariff.
- In TCO mode, annual extras are summed and divided by 12.
- External backup monthly cost is added separately.
- Own monthly cost = electricity + annual extras/12 + monthly backup.
- Monthly savings = comparable cloud cost − own monthly cost.
- Simple payback = hardware cost ÷ monthly savings, only if monthly savings are positive.
- Net difference over horizon N years = cloud cost × 12 × N − (hardware cost + own monthly cost × 12 × N).
- Positive net difference means lower modeled cost for own hardware.

These are the reference formulas, not an independent guarantee that the model captures every real-world cost. Do not change them silently. Check for double counting and ensure the cloud comparison is genuinely equivalent in CPU/GPU, RAM, storage, traffic, SLA, redundancy, and support.

Known exclusions stated in the reference UI include downtime, administration labor, taxes, financing cost, and residual equipment value.

## 5. Known recent audit history

An independent reviewer identified six pre-publication concerns in a previous iteration:
1. Deployment filename should be `index.html` at the GitHub Pages root.
2. Preset deep links must restore and highlight the matching scenario card.
3. No external runtime scripts/dependencies should undermine standalone/privacy claims.
4. Privacy wording must not contradict analytics/tracking behavior.
5. Empty, negative, invalid, and out-of-range inputs must be rejected without NaN/Infinity/stale results.
6. Outbound CTAs should carry campaign UTM parameters.

A later candidate 2.0 snapshot was prepared with fixes claimed for these concerns, including root `index.html`, preset restoration, inline-only runtime, privacy wording, validation, and UTM attribution. Static JavaScript checks were reported; full browser E2E was explicitly **not** completed at that time.

**Current owner report:** Some buttons do not work. This is an open defect report. Do not assume the cause or claim it is fixed until reproduced.

### Potential issue worth specifically testing (not yet confirmed as the owner's reported failure)
In the reference snapshot, the Copy button and the non-Web-Share fallback rely on `navigator.clipboard.writeText`. Clipboard access can be unavailable or rejected in `file://`, insecure contexts, or browsers without permission. Test the actual target browsers and provide a graceful fallback where feasible. Distinguish browser security policy from a code defect.

Other likely areas to test include:
- `navigator.share` availability and cancellation behavior.
- Event listener initialization and missing element IDs.
- Buttons that are disabled until a valid calculation.
- Mobile layout / tap targets / sticky panel behavior.
- Deep-link state restoration and active card synchronization.
- CTA URL/UTM construction.

## 6. Interaction inventory expected in the reference UI

- Three preset cards: VPS, GPU, NAS.
- Two calculation mode buttons: Quick, Full TCO.
- Calculate button.
- 3D pause/resume button.
- 3D view-angle button.
- Share result button.
- Copy figures button.
- Three outbound CTA anchors: Boosty, business audit, Telegram.
- Inputs and selects that trigger recalculation on change.

Every visible interactive control must have an actual action. No dead buttons, placeholder `href="#"`, silent failures, or misleading success messages.

## 7. Required engineering workflow

### Phase A — read-only preflight
- Confirm repository root, branch, HEAD, working tree.
- Confirm GitHub Pages source and exact served `index.html`.
- Inventory every interactive control and its event listener/action.
- Reproduce failures in browser and capture console/network evidence.
- Report findings before editing.

### Phase B — scoped repair
- Fix only confirmed interaction defects and directly related defects.
- Preserve the visual identity and product architecture.
- Use safe DOM APIs (`textContent`, element creation) for dynamic output.
- Avoid adding dependencies, framework, backend, analytics, cookies, or storage.
- Do not change formulas, legal statements, contact URLs, or business assumptions without approval.

### Phase C — verification
- Test all preset cards and deep links.
- Test Simple/TCO toggles.
- Test valid and invalid calculations.
- Test all RAID modes and invalid configurations.
- Test 3D controls.
- Test Share and Copy with and without Web Share / Clipboard support.
- Test CTA destinations and UTM parameters.
- Test keyboard and mobile viewport.
- Inspect console and network activity.
- Run syntax checks and repository checks.
- Mark each test PASS / FAIL / NOT RUN with evidence.

## 8. Governance and authority

### Approved facts
- Product is ServerPayback Lab.
- Static, standalone architecture is the intended direction.
- GitHub Pages is the intended deployment target.
- VPS/GPU/NAS are the core scenarios.
- The calculator should compare own hardware with a comparable cloud service.
- No push/deploy/commit is authorized by this handoff.

### Pending implementation work
- Reproduce the owner's report that some buttons do not work.
- Identify exact root causes.
- Fix confirmed issues.
- Complete browser interaction QA.
- Produce an audit report and update this handoff if verified facts change.

### Pending owner decisions
- Any change to formulas or economic assumptions.
- Any change to external CTA destinations or fundraising figures.
- Any analytics, telemetry, backend, accounts, persistence service, or new dependencies.
- Any public deployment, push, release, or commit unless separately authorized.

Use the exact status phrase for unapproved proposals: **PROPOSED — OWNER APPROVAL REQUIRED**.

## 9. Required project documentation after repair

Create or update:
- `docs/SERVERPAYBACK_INTERACTION_AUDIT.md` — inventory, reproduced defects, root causes, fixes, test evidence, remaining risks.
- `docs/SERVERPAYBACK_AI_HANDOFF.md` — concise current architecture and instructions for the next AI.

Keep this Knowledge Sarcophagus as a portable context document. Update version/date and mark uncertain details clearly; do not convert assumptions into facts.

## 10. Handoff prompt for the next AI

You are continuing ServerPayback Lab. First read this Knowledge Sarcophagus and the current repository README, then inspect the actual repository state. The current owner report is that some buttons do not work. Do a read-only inventory and reproduce each failure before editing. Fix confirmed interaction defects only, preserve the standalone single-file GitHub Pages architecture, and do not change economics, legal text, URLs, or product scope without owner approval. Run browser interaction tests and report PASS/FAIL/NOT RUN with evidence. Never claim full QA if browser E2E was not performed. Do not commit, push, publish, or deploy.

---

## 11. Snapshot integrity note

This handoff is based on the supplied ServerPayback Lab 2.0 reference HTML inspected on 2026-12-09. It is not a substitute for repository preflight. If the actual project has moved on, preserve the history but treat the current repository as authoritative and revise this document with evidence.
