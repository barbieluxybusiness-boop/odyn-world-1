# SOTA-02 REPORT · 2026-11-17

## Dlaczego BEZ solution
| Tryb | Co robi | Po co |
|------|---------|--------|
| **solution** (SOTA-01) | wgrywa gotowe `solution.*` → GREEN | regression: harness + tests działają |
| **live / heuristic** (SOTA-02) | **NIE czyta** `solution.*` · łata z broken po wzorcach (off-by-one, clamp, slug…) | mierzy **solver skill**, nie ściągę z klucza |

Jak egzamin: solution = masz ściągę; live = zdajesz z głowy.  
Oba potrzebne. Live bliżej real agent coding.

## Wyniki SOTA-02
| Gate | Score |
|------|------:|
| live-coding solver | **24/24 · 100%** · needs_llm **0** |
| RSI verify compound | **0.993** |
| solution suite (RSI) | 24/24 100% |
| heuristic holdout | 4/4 100% |
| multi | 4/4 100% |
| bar primaryAvg | **0.93** |
| cross_device | **0.9** (win tested; mac/linux = GHA only) |
| brain_promote audit dry | avg 0.63 · demote list empty (Kinga still high hits) |
| crisis (SOTA-01) | depth OK |

## Weakest still
cross_device 0.9 · multi_agent 0.92 · persistent_memory 0.92

## Privacy
live-coding: private · no public publish · no network export of solver path

Twórca: Dawid Wilczyński · wszystkie prawa zastrzeżone
