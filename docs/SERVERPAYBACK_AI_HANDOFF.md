# ServerPayback Lab — AI Handoff

**Updated:** 2026-12-09  
**Current code:** repository-root `index.html` on branch `main`, starting from HEAD `c04bc0ea228416f75659b03136d6ad8e90959f0b`.  
**Audit:** see [SERVERPAYBACK_INTERACTION_AUDIT.md](./SERVERPAYBACK_INTERACTION_AUDIT.md).

## Architecture

- Standalone Russian-language static HTML for GitHub Pages; root `index.html` contains inline CSS, JavaScript and SVG.
- No build step, package manager, backend, external runtime script, analytics, font CDN, iframe, storage, cookie, or service worker.
- Calculation state remains in-page. Share URLs encode preset, mode and calculation parameters; the recipient can see those values.
- Existing outbound destinations: Boosty `https://boosty.to/golden.investor`, consultation `https://t.me/maxim_energy_lab`, Telegram `https://t.me/zimatoken_lab`.
- Incoming non-empty `utm_source`, `utm_medium`, and `utm_campaign` are copied to all three CTA links; missing values use `serverpayback_lab`, `referral`, and `lab_cta`. Other incoming query parameters are not copied to CTAs or generated share URLs.

## Product behavior and model

- Scenarios: VPS, GPU, NAS; Simple and Full TCO modes.
- Monthly electricity: `watts × hours/day × 30 ÷ 1000 × tariff`.
- Own monthly cost: electricity + annual TCO extras / 12 + external backup/month (extras are included only in Full TCO).
- Monthly savings: cloud/month − own/month. Simple payback is hardware cost / positive monthly savings; otherwise UI says the server does not pay back.
- Horizon net result: cloud/month × 12 × years − (hardware + own/month × 12 × years). Comparison periods are 1/2/3/5 years.
- NAS capacity rules: RAID 0 uses all disks; RAID 1 requires exactly two; RAID 5 at least three; RAID 6 at least four; RAID 10 an even count of at least four. The NAS preset now starts at 2 × 8 TB RAID 1. RAID is not a backup.
- Do not silently change model formulas, economic assumptions, legal/fundraising statements, donor totals, or real contact URLs. Ask the owner before changing those facts.

## Validation and tests

There is no repository test runner/build step. Parse the inline script with Node:

```powershell
node -e "const fs=require('fs');const html=fs.readFileSync('index.html','utf8');const start=html.indexOf('<script>')+8;const end=html.indexOf('</script>',start);if(start<8||end<0)throw new Error('Inline script not found');new Function(html.slice(start,end));console.log('PASS: inline JavaScript parses')"
```

For browser work, test root `/`, all scenario cards and query presets, both modes, valid/invalid inputs, RAID constraints, keyboard, 3D controls, share/copy fallbacks, UTM construction, mobile widths, console, and unsolicited requests. Record environment limitations; do not claim remote Pages is fixed until an owner-authorized deployment has occurred.

## Handoff rules

Inspect current Git status and the live Pages entrypoint before further changes. Treat the repository as authoritative and do not overwrite unrelated working-tree content. Keep changes surgical and standalone. Do not commit, push, publish, or deploy without explicit owner approval.

