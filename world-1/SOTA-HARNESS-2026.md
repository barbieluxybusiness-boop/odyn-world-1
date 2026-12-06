# SOTA Harness 2026 — implementowalne wzorce → ścieżki ODYN

**Cel:** harness > sam model (Manus / Claude Code / Cursor class).  
**Zasada:** każdy wzorzec ma **ODYN path** (istniejący lub target). Zero paper-only.

Źródła wzorców: praktyka agentic coding 2025–2026 (planner–worker, FS context, steering md, SDD, isolation, verify gates) + lokalny stack ODYN. Nie kopiuj proprietary code — kopiuj **kształt pętli**.

---

## 1. Planner–Worker

**Wzorzec:** peer (planner) kroi cel → workers z pełnym briefem → synteza + verify u peera. Workers nie „zgadują kontekstu”.

| Element | Implementacja ODYN |
|---------|-------------------|
| Planner | Główna pętla peera / Agent-Twórca (`skills/agent-tworca.md`, `skills/multiagent.md`) |
| Worker spawn | `spawn_agent` / `spawn_agents_parallel` (role: explore\|implement\|research\|review\|business\|evolve) |
| Brief | task = cel + paths + constraints + done-definition + „nie ruszaj trust.js” |
| Depth/RAM | depth cap; RAM gate przed parallel; DEFAULT_SUB_ROUNDS nisko (1–3 rundy celu) |
| Synteza | peer: 5–10 linii + ścieżki, nie raw dump |
| Kod target | `odyn/src/harness.js` (orchestration hooks), `task-router-lite.js`, subagent contract |

**Gate:** worker bez verify paths w task = niedopuszczalny brief.

---

## 2. FS-as-context (filesystem = pamięć robocza)

**Wzorzec:** dysk jest źródłem prawdy; prompt trzyma wskaźniki, nie całą historię. Task state, spec, logi, artifacts — pliki.

| Element | ODYN path |
|---------|-----------|
| Steering root | `~/.odyn/ODYN.md` |
| Task ledger | `~/.odyn/ephe/task-state.json` (+ recitation w pętli) |
| Memory tiers | `memory.md`, `brain/*`, `memory/l1-traces`, `l2-policies`, `l3-env` |
| Atlas | `brain/atlas.json` · tool `atlas_read` |
| Self / evolve | `self.md`, `evolution.md`, `apex.md` |
| World pack | `~/.odyn/world-1/*` |
| Templates | `~/.odyn/templates/**` |
| Kod | read/write/str_replace + `verify_work`; unikaj „pamiętam że plik…” bez read |

**Gate:** claim o pliku bez `read_file` / `verify_work` = spekulacja.

---

## 3. Steering MD (CLAUDE.md / AGENTS.md class)

**Wzorzec:** jeden krótki kontrakt w repo/home, wczytywany jako twarda polityka tury — nie chowany w 40k tokenach chatu.

| Element | ODYN path |
|---------|-----------|
| Primary steering | `~/.odyn/ODYN.md` |
| Ambition + arenas | `~/.odyn/world-1/MANIFESTO.md` |
| Skill lock | `~/.odyn/skills/world-number-one.md`, `skills/apex.md` |
| Heuristics | `~/.odyn/brain/heuristics/*.md` (w tym `world-1-ambition.md`) |
| Domain playbooks | `~/.odyn/skills/*.md`, `workflows/*` |

**Gate:** konflikt steering vs impuls modelu → wygrywa steering + trust boundary.

---

## 4. Spec-driven development (req → design → tasks)

**Wzorzec:** zanim kod/feature na poważnie — trzy artefakty. Zmniejsza thrash i fake-done.

| Artefakt | ODYN template | Użycie |
|----------|---------------|--------|
| Requirements | `~/.odyn/templates/spec/requirements.md` | Problem, user, constraints, non-goals, acceptance |
| Design | `~/.odyn/templates/spec/design.md` | Approach, components, paths, risks, out-of-scope |
| Tasks | `~/.odyn/templates/spec/tasks.md` | Ordered checklist, owners (peer/worker), verify per task |

**Flow:** copy templates → fill → implement by tasks → tick + verify → evolve_log.

**Gate:** task bez acceptance/verify = nie „done”.

---

## 5. Multi-agent isolation

**Wzorzec:** izolacja kontekstu i side-effects; wspólny tylko kontrakt + artefakty na dysku.

| Element | ODYN |
|---------|------|
| Trust inherit | Worker dziedziczy trust; **nie** omija `trust.js` / HARD_PROTECT |
| Client isolation | Zero mieszania klientek; osobne paths/readings |
| Workspace | Jasny `cwd` / paths w briefie; unikać global smash |
| Secrets | Nie logować .env / app passwords w raportach workerów |
| Review separation | Review worker ≠ ten sam tor co implement (checklist) |
| Contracts | `evolution/**/SUBAGENT*`, `skills/subagent-training.md` |
| Kod target | harness spawn wrappers, `inventions-turn-guard.js` (gdy obecny) |

**Gate:** parallel tylko na niezależnych osiach; po parallel — peer merge + verify.

---

## 6. Verify gates

**Wzorzec:** „done” jest funkcją dowodu, nie tonu pewności.

| Gate | Tool / path | Kiedy |
|------|-------------|--------|
| Existence | `verify_work` | po serii write |
| Behavior | `build_run` / `run_terminal` smoke | po kodzie/skryptach |
| Content | `read_file` spot-check | po dużym gen |
| Outcome | `brain_outcome` | won/lost/wait |
| Durability | `evolve_log` + proof path | po skoku mocy |
| Ambition | skill `world-number-one` bar | gdy trigger #1 / world-class |
| Security | nie ruszać trust.js; `trust_status` | zawsze |

**DONE formula:**

```
DONE = path + verify + (smoke jeśli code) + honest ceiling + next
```

---

## Mapa wzorzec → plik (checklist implementacji)

| # | Wzorzec | Docs | Skill | Kod / ephe | Template |
|---|---------|------|-------|------------|----------|
| 1 | Planner–worker | ten plik §1 | multiagent, agent-tworca | harness.js, task-router-lite | — |
| 2 | FS-as-context | §2 | memory-tiers | ephe/task-state.json, atlas | task-state.json |
| 3 | Steering md | §3, ODYN.md | apex, world-number-one | — | — |
| 4 | Spec-driven | §4 | world-number-one, qa-review | — | templates/spec/* |
| 5 | MA isolation | §5 | multiagent, subagent-training | spawn_*, turn-guard | — |
| 6 | Verify gates | §6 | reliability, qa-review | verify_work, build_run | done-report.md |

---

## Anti-patterns (SOTA reverse)

- Planner pisze 2k słów zamiast briefu + spawn  
- Worker bez paths / bez verify  
- „Zrobione” bez `verify_work`  
- Steering sprzeczny z trust (próba obejścia)  
- Spec pominięty na dużym feature → thrash  
- Fake AGI claim zamiast raise bar na weakest axis  

---

## Next implement (kod, gdy brak pliku)

1. `odyn/src/harness.js` — central hooks: task-state recitation, verify-before-done, workerContract inject  
2. `odyn/src/world-bar.js` — score 4 osi + weakest  
3. Wire: load `ODYN.md` + world-1 ambition w system path peera  

*Proof: ten plik. Trust.js nietykalny.*
