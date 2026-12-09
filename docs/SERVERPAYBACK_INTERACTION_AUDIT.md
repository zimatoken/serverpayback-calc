# ServerPayback Lab — Interaction Audit

**Audit date:** 2026-12-09  
**Repository:** `D:\serverpayback-calc`  
**Branch / HEAD:** `main` / `c04bc0ea228416f75659b03136d6ad8e90959f0b`  
**Entrypoint:** tracked repository-root `index.html`; the README links to `https://zimatoken.github.io/serverpayback-calc/`, and that live root loaded during the audit. It is the only `index.html` found in the workspace. The live Pages configuration/deployed commit was not independently queried.  
**Working tree at preflight:** only the pre-existing untracked `SERVERPAYBACK_LAB_AI_KNOWLEDGE_SARCOPHAGUS_v1.0.md`; left untouched. No commit, push, or deployment was performed.

## Scope and method

Inspected the actual root file and tracked files, read the live Pages root in the browser, and reproduced reported interaction defects there before editing. Post-fix browser checks ran against the local root file (`file:///D:/serverpayback-calc/index.html`) because the integrated browser could not connect to a local HTTP listener. The live site still has the pre-fix version because deployment was not authorized.

## Interactive control inventory

| Visible control / element | Selector | Action and expected result |
|---|---|---|
| 3D pause / resume | `#rotateBtn` | Toggles `.paused`; label switches between “Ⅱ Пауза” and “▶ Вращать”. |
| 3D angle | `#viewBtn` | Toggles `.side-view` on `#server3d`. |
| VPS / GPU / NAS scenario cards | `.preset[data-preset]` | Selects the card, loads scenario values, toggles GPU/NAS sections, recalculates. NAS now also loads a valid 2-disk, 8-TB, RAID 1 setup. |
| Quick / Full TCO | `#simpleMode`, `#tcoMode` | Sets active mode, shows/hides TCO inputs, recalculates; extra TCO costs are used only in TCO mode. |
| Calculate | `#calculate` | Runs validation and calculation; works with click and keyboard activation. |
| Infrastructure fields | `#hw`, `#cloud`, `#watts`, `#hours`, `#kwh`, `#life` | On `change`, validates and recalculates. |
| NAS fields | `#diskCount`, `#diskSize`, `#raid` | On `change`, validates the active NAS configuration, reports capacity or an inline error, and recalculates. |
| TCO fields | `#ups`, `#cooling`, `#maint`, `#repair`, `#backup` | On `change`, validates/recalculates; values affect results only in Full TCO mode. |
| Share result | `#share` | Uses Web Share where available; otherwise copies the summary/link. A native-share cancellation is ignored. Disabled when there is no valid current result. |
| Copy figures | `#copy` | Copies summary/link; Clipboard API failures fall back to a temporary selected textarea and `execCommand('copy')`. Disabled when there is no valid current result. |
| Boosty support | `.boosty` | Normal outbound link to `https://boosty.to/golden.investor`. |
| Business audit | `.consult` | Normal outbound link to `https://t.me/maxim_energy_lab`. |
| Telegram lab | `.telegram` | Normal outbound link to `https://t.me/zimatoken_lab`. |

All 10 buttons have visible names and `type="button"`. Inputs/selects are associated with labels. No placeholder `href="#"` CTA was found.

## Confirmed defects and repairs

| Control / scenario | Reproduction before fix | Root cause | Severity | Repair |
|---|---|---|---|---|
| NAS preset | Click NAS. Its initial 4 disks + RAID 1 combination was rejected, so result/share controls were cleared. | The page required exactly 2 disks for RAID 1 but the preset supplied no disk defaults, leaving the incompatible static 4-disk value. | Medium | Selecting NAS now loads 2 disks × 8 TB with RAID 1; incoming URL values still override defaults. |
| Copy / Share fallback | Disable `navigator.clipboard` and `navigator.share`, then click Copy or Share. Both ended in an error toast without an alternate path. | Both handlers relied on `navigator.clipboard.writeText`; Share’s fallback was therefore unavailable in browsers without Clipboard API or permission. | Medium | Added a selected-temporary-textarea `execCommand('copy')` fallback. Share falls back to copying when Web Share is unavailable or fails; cancellation (`AbortError`) remains non-error. Failures still produce an explicit toast. |
| Narrow mobile layout | Set viewport to 390 px. The calculator panel reached 492 px wide and the document scroll width became 504 px. | A grid child’s intrinsic minimum width let the panel exceed its one-column responsive grid. | Medium | The narrow layout now uses a zero-minimum grid track and lets panels shrink; small-screen 3D/mode/share buttons receive a 44 px minimum height. |

No calculator formulas, economic assumptions, real CTA destinations, legal claims, persistence, or external runtime dependencies were changed.

## Verification matrix

| Area | Result | Evidence |
|---|---|---|
| Repository / entrypoint preflight | PASS | `git rev-parse`, branch/status and tracked-file checks; one workspace `index.html`; live README Pages URL loaded. |
| Live root, pre-fix reproduction | PASS | Reproduced invalid NAS defaults and clipboard-only fallback failures in the browser at the Pages root. |
| Local HTTP preview | NOT RUN | Browser attempts to open `http://127.0.0.1:8765/` failed (`ERR_CONNECTION_REFUSED` / `ERR_FAILED`) in this environment. A local `file:///` page was available and used for post-fix interaction tests. |
| Post-fix syntax | PASS | Node parsed the inline script using `new Function(...)`. |
| VPS/GPU/NAS presets and active state | PASS | VPS baseline loaded; GPU set 900,000 ₽ / 1,200 W and displayed GPU-only section; NAS loaded a valid 2-disk RAID 1 capacity of 8 TB. |
| Preset deep links | PASS | NAS deep link restored custom 6 × 12 TB RAID 6 + TCO inputs; unknown preset stayed on VPS without a runtime error. Generated share URL round-trip restored GPU, TCO mode, and all calculation fields while dropping unrelated query/UTM values. |
| Modes / calculations | PASS | Simple VPS: 281 ₽ electricity/month, 3,219 ₽ modeled savings/month. Full TCO: 1,781 ₽ own cost and 1,719 ₽ savings/month. Returning to Simple removed TCO costs. GPU produced a finite 14.7-month payback. No-payback case displayed “Не окупится”, not Infinity/NaN. |
| Calculation input validation | PASS | Empty, whitespace, `Infinity`, `1e309`, zero hardware cost, negative hardware cost and hours above 24 marked invalid, cleared stale results, and disabled Share/Copy. |
| NAS / RAID | PASS | Capacity checks for RAID 0/1/5/6/10 and invalid RAID 1/5/6/10 disk combinations. Zero disk size and invalid setups cleared stale results; capacity text says RAID is not a backup. |
| Keyboard / 3D controls | PASS | Calculate activated with Enter; pause/resume labels and 3D angle class toggled in both directions. Keyboard focus-visible browser outline was observed. |
| Copy / Share | PASS | Clipboard-success and Web Share paths were exercised with browser mocks. With Clipboard API unavailable, browser fallback showed successful copy; Share fallback also showed success. Mocked `AbortError` left no error toast. |
| Outbound CTA URLs / UTM | PASS | Verified all three existing host/path destinations. Incoming source/medium/campaign values containing spaces/slashes were preserved and encoded; unrelated query parameters were not propagated. CTA clicks themselves were not performed. |
| Responsive / touch | PASS / NOT RUN | Widths 320/360/390 px had no document horizontal overflow after fix; controls were visible and usable with browser clicks, and small-screen control heights measured 44 px. Actual touch-device emulation was unavailable in the browser context. |
| Console / runtime / network | PASS | No uncaught errors or console errors on post-fix local-file load; no external resource requests were observed. On live root pre-fix, only the document request was recorded, with no console/page errors. |
| Live Pages after changes | NOT RUN | No deployment or remote change was authorized. The live URL therefore still serves the pre-fix page until the owner deploys. |

## Remaining risks / owner decisions

- Clipboard fallback depends on browser support/security policy for `document.execCommand('copy')`; if both clipboard paths are blocked, the UI reports failure rather than claiming success.
- A real native share sheet and touch hardware were unavailable for testing. Native-share cancellation behavior was covered with a mocked `AbortError`.
- Pages settings and the exact deployed commit were not queried. The root entrypoint is supported by the tracked root file, repository README URL, and the live site response.
- Actual outbound navigation was intentionally not followed; destination URLs and campaign query strings were inspected in-page.

