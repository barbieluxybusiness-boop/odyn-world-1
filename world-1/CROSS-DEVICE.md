# Cross-device matrix

ts: 2026-12-06T04:01:18.064Z
score (honest): **0.9**
host_now: win32/x64 node v24.16.0
tested_macos: false · tested_linux: false

## Required portable files
- OK `package.json` (3852b)
- OK `bin/odyn.js` (20201b)
- OK `src/agent.js` (44641b)
- OK `src/runtime-platform.js` (5315b)
- OK `src/trust.js` (6192b)
- OK `src/portable-smoke.js` (3509b)
- OK `src/rsi-kernel.js` (25307b)
- OK `src/cross-device-matrix.js` (4588b)
- OK `LICENSE` (1074b)
- OK `NOTICE` (1440b)
- OK `scripts/smoke-release.mjs` (3331b)
- OK `scripts/_smoke_rsi.mjs` (1250b)
- OK `install.sh` (906b)
- OK `install.ps1` (954b)

## Honest note
macOS/Linux live runners untested on this laptop — matrix is defined in GHA; claim ship only after green artifacts

## Next
- Owner: enable GHA on push or workflow_dispatch → collect ubuntu/mac/win green
- Mark tested_macos/linux true only from CI artifact evidence
- PRIVATE STAGE: no public publish without owner seal

Twórca: Dawid Wilczyński · wszystkie prawa zastrzeżone
