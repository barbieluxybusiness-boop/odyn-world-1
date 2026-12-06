# Crisis drill (PRIVATE)

ok: **true** · score=1 · ready=4 · local=true
privacy_ok: true

## Scenarios (top rungs fail)
- dead[—] → next **xai_oauth**
- dead[xai_oauth] → next **xai_api_key**
- dead[xai_oauth,xai_api_key] → next **openai_compat**
- dead[xai_oauth,xai_api_key,gemini_stun] → next **openai_compat**
- dead[xai_oauth,xai_api_key,gemini_stun,openai_compat] → next **ollama_local**

failover depth OK (≥2 rungs)

Twórca: Dawid Wilczyński · wszystkie prawa zastrzeżone
