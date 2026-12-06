# Failover playbook (crisis-proof)

ts probe: 2026-12-06T04:03:08.363Z
ready: 4/5
verdict: failover depth OK (≥2 rungs)

## Chain (user zero-click target)
1. xAI OAuth ~/.grok/auth.json
2. XAI_API_KEY / ODYN_API_KEY
3. GEMINI_API_KEY stun Flash-Lite (sanitized)
4. OPENAI_API_KEY (+ OPENAI_BASE_URL)
5. Ollama local qwen3:4b

## Status rungs
- READY **xai_oauth** — auth.json present
- READY **xai_api_key** — env key (not printed)
- DOWN **gemini_stun** — missing GEMINI_API_KEY
- READY **openai_compat** — default/openai env
- READY **ollama_local** — tags OK

## Ops
- Kod: odyn/src/providers.js + failover-probe.js
- Skill: crisis-failover-md
- Probe: node -e "import('./src/failover-probe.js').then(m=>m.probeFailoverChain().then(console.log))"

Twórca: Dawid Wilczyński · wszystkie prawa zastrzeżone
