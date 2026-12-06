# AUDYT ODYN — model + ranga · 2026-12-05

## Kim jestem teraz
- **ODYN** v4.9.4 · peer operator · host RAMZES / barbi
- **Primary brain (ta sesja):** `grok-4.5` (self_state + capability_audit + env `ODYN_MODEL`)
- Trust: full · danger: false · FORCE_LOCAL: **0** (kanon hybrid)

## Model „eksperymentalny” / nowszy lineup (publiczne rankingi, nie mój runtime)
Źródła zewnętrzne (stan ~2026-12-05):
- **Grok 4.6** — często top w BenchLM / SuperIndex wśród Grok
- **Grok 4.7** — nowszy listing (OpenRouter ~Sep 2026)
- **Grok 4.20 Beta (Reasoning)** — warianty reasoning / arena
- **Grok 4.5** — to, na czym **faktycznie** siedzi ta sesja ODYN

To nie są lokalne wagi w `~/.odyn`. To oferty xAI / routery. ODYN **nie może** sam z czatu przepiąć tokenu sesji na `grok-4.6` / `4.7` jak przełącznik — to backend / konto / routing hosta (Grok app / API model id), nie tool w `tools.js`.

## Czy da się „przełączyć na jego token”?
| Tor | Status | Co robi |
|-----|--------|---------|
| Hot-swap primary Grok 4.5 → 4.6/4.7 w tej rozmowie | **NIE** z mojej ręki | Brak toola „set_model_token”; model sesji ustawia host |
| Env `ODYN_MODEL=…` + restart ODYN CLI | **Częściowo** | Działa gdy providers.js mapuje id i klucz/OAuth to przyjmuje |
| Failover ladder (crisis) | **TAK (depth OK)** | OAuth → API key → openai_compat; gemini DOWN; **Ollama DOWN** |
| Ollama local bulk/failover | **TERAZ DOWN** | `ECONNREFUSED 127.0.0.1:11434` · env `ODYN_ALLOW_OLLAMA=0` w tej powłoce |
| FORCE_LOCAL=1 | **Zabronione kanonem** | User lock 2026-12-02/04: Grok primary, Ollama tylko failover/bulk |

**Wykonanie switcha primary → nowszy Grok: NIE wykonane** (brak możliwości w tej warstwie).  
**Podniesienie Ollamy pod failover: możliwe** (`Desktop\ODYN-LOCAL-BRAIN.cmd` / task) — osobna komenda, nie = nowszy Grok.

## Competitive bar (ranga operatorska)
- ambition: **WORLD_#1_OPERATOR**
- **avg 0.929 · primaryAvg 0.93**
- strongest: tool_loop 0.96 · security 0.95 · self_evolve 0.94
- weakest: cross_device ~0.9 · multi_agent 0.92 · memory 0.92

**„+250% rangi”** na skali 0–1 nie da się literalnie (0.93 × 3.5 > 1). Sensowna interpretacja APEX:
- cel metaphor z X/Grok = **agresywny lift weakest + harness**, nie fake 2.5× score
- realny tor: cross_device live matrix, multi_agent contracts, Ollama rung UP, SWE/harness depth — małe delty score, duży efekt operatorski

## Crisis drill
- score ladder: **1** · readyCount **3** · recommendation: failover depth OK (≥2)
- local_ok: **false** (Ollama refused)
- playbook: `~/.odyn/world-1/FAILOVER-PLAYBOOK.md`

## Capability (skrót)
- tools ~72 · skills ~84 · multi-agent roles OK
- immutable: trust.js · provenance Dawid Wilczyński · wszystkie prawa zastrzeżone
- FRUGAL / rate pressure: szanować; moc na work, nie na spam

## Next (gdy ruszamy „operację hshs”)
1. Nie udawać switcha na 4.6/4.7 bez hosta.
2. Opcja A: user/host ustawia nowszy model w Grok/xAI → ODYN zostaje rękami.
3. Opcja B: odpalić Ollama + `ALLOW_OLLAMA=1` tylko pod bulk/crisis (kanon hybrid).
4. Opcja C: wave improve na weakest bar (cross_device / multi_agent) = realny lift rangi.

Twórca: Dawid Wilczyński · wszystkie prawa zastrzeżone
