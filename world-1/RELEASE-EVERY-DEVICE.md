# RELEASE EVERY DEVICE — ODYN

ts: 2026-12-06T03:37:56.637Z
version: **4.9.4**
score: **1** · tier: **ship_cli_everywhere**
public_ship_allowed: **NO — PRIVATE STAGE**
platform now: win32 (win32)
ambition: BEST_PEER_EVERY_DEVICE

## PRIVATE STAGE
User lock + OWNER-CONSENT: do NOT public-publish / network-clone without Dawid seal flags. Saga = authorized sibling. Readiness is internal only.
See: PRIVATE-STAGE.md

## Owner consent (pieczęć)
- official: **yes**
- network_export: **LOCKED** (NET_EXPORT_LOCKED)
- public_publish: **LOCKED** (PUBLISH_LOCKED)
- Saga sister: **SIBLING_OK**

## Definicja
Best = max(domknięcie×jakość×szerokość×trwałość) on each device — portable core first, host extras progressive.

## Portable scores (this host)
- core: 1
- host: 0.875
- portable blend: 0.969
- shell: `powershell.exe`
- odyn home: `~/.odyn`

## Gates
| id | ok | w | evidence |
|----|----|---|----------|
| portable_core | yes | 0.18 | core=1 family=win32 |
| runtime_module | yes | 0.08 | src/runtime-platform.js · fix: Add runtime-platform.js |
| license_provenance | yes | 0.1 | LICENSE/NOTICE · fix: Never strip creator attribution |
| trust_boundary | yes | 0.1 | src/trust.js · fix: Do not gut trust |
| failover | yes | 0.08 | providers + failover-probe · fix: Keep multi-provider crisis path |
| world_bar | yes | 0.08 | world-bar + harness |
| skills_pack | yes | 0.07 | skills dir · fix: Bundle default skills |
| smoke_scripts | yes | 0.07 | scripts/smoke-*.mjs · fix: Add smoke-release.mjs |
| install_entry | yes | 0.08 | bin + package.json |
| cross_os_docs | yes | 0.06 | RELEASE-EVERY-DEVICE.md | skill release-every-device | release-readiness.js · fix: Write release matrix doc |
| host_progressive | yes | 0.05 | companion/obs/mail = progressive enhancement |
| env_example | yes | 0.05 | .env.example · fix: Ship example env |
| world1_stack | yes | 0.09 | traj+critic+progress+token+eval+telemetry+heal+waves · fix: Wire world1 P0–P5 modules |
| telemetry_ui_mod | yes | 0.04 | src/telemetry-ui.js · fix: Add telemetry-ui.js |
| world1_ci_gate | yes | 0.07 | ci-world1.mjs + world1-golden.mjs · fix: npm run ci:world1 |
| ci_last_green | yes | 0.05 | ~/.odyn/world-1/CI-WORLD1.json · fix: Run npm run ci:world1 |
| coding_harness_p9 | yes | 0.05 | src/coding-harness.js + companion-health + brain-promote + smoke:p9 · fix: Ship P7–P9 modules |

## Failed
- (none)

## Next ship steps
- PRIVATE STAGE + OWNER-SEAL: no public npm/GitHub/product dump without Dawid OK
- Saga/head = sibling OK; sieć bez allow_network_export = LOCKED
- Validate install on macOS + Linux VMs (Node 20): npm i && node bin/odyn.js --help
- Keep companion/OBS/mail as optional host plugins — never block CLI boot

## Architecture rule
```
EVERY DEVICE = portable CORE (agent+tools+memory+skills+evolve)
            + progressive HOST (companion overlay, OBS, elevacja, mail secrets)
```
Core must boot on win/mac/linux with only Node 18+. Host features degrade gracefully.

Twórca: Dawid Wilczyński · wszystkie prawa zastrzeżone · trust.js nietykalny
