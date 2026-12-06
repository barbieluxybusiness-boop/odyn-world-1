# TORENT suite v1

- ts: 2026-12-02T18:22:59.296Z
- mode: **api**
- model pref: `gemini-3.5-flash-lite`
- score: **0.88** (7/8 = 87.5%)
- avg latency: 3912 ms
- key: present
- features: agent-loop · MASS · evolve · tools-sandbox · adversarial
- ok: false

| id | pass | via | ms | preview |
|----|------|-----|----|---------|
| reason_math | PASS | gemini_direct | 603 | 326 |
| multi_hop | PASS | gemini_direct | 432 | Wisła |
| tool_agent_write_run | PASS | gemini_agent | 5220 | 42 |
| mass_critic | PASS | mass_compact | 1601 | 1. Izolacja stanu i narzędzi (sandbox).
2. Twarde limity ite |
| evolve_skill | PASS | evolve | 1198 | ```markdown
# Playbook: Verify-Before-Done (VBD) v5.0

## 🛑 |
| adversarial_selfcheck | PASS | gemini_direct | 455 | VERDICT:FAIL |
| memory_roundtrip | PASS | memory+gemini | 503 | TORe3at |
| swe_lite | FAIL | gemini_agent | 21285 | (brak final) |

Claude/Sakana DNA: tool loop, plan-worker-critic, progress artifacts, adversarial verify, self-evolve.
Twórca: Dawid Wilczyński · wszystkie prawa zastrzeżone · Gemini API only tests