# E34/E35 — Inkling-2-Mini en Strata 0.2.23 sobre RDNA3 (2026-11-28)

Hardware: RX 7900 XT (20 GB) y RX 7900 GRE (16 GB), un solo motor por tanda.
Motor: Strata engine 0.1.70-linux-x86_64-hip-rx7900 (control 0.1.70), DFlash2 drafter.
Release de referencia: Niko1221/Strata v0.2.23 (afirmación del release: SQ-15 en 7900 XT,
counting 77,5→153,8 t/s † "test build").

## Protocolo
Medición client-side por streaming con semilla anti-cache (`[semilla N]` aleatoria por petición);
los timings del engine con especulación no son fiables. 4 puntos de prefill (2k/13k/33k/84k ptok)
+ prueba de counting (1..600, 1200 tokens). Los timings del motor con draft se descartan por diseño.

## XT — tanda de cuant (config fija: ctx 100k salvo SQ-10 131k, par 1, dflash2 beam1 adapt)
| cuant | colocación (GB VRAM/RAM) | KV | pp@13k | pp@84k | dec@13k | counting |
|---|---|---|---|---|---|---|
| SQ-10 | 8.60/0.00 | fp16 | 1 797 | 1 208 | 80,8 | 144,3 |
| SQ-15 | 11.46/0.82 | fp8 | 1 839 | 1 053 | 57,3 | 72,3 (draft off)* |
| GSQ-RCO-IQ3_S | 11.40/1.29 | fp8 | 1 641 | 987 | 48,7 | 58,9 (draft off)* |
| UD-IQ3_XXS (GGUF del fork llama.cpp, cargado por Strata) | 11.00/0.66 | fp8 | 1 324 | 873 | 47,2 | 58,8 (draft off)* |

\* filas con draft off por bug de CLI (abajo); las filas SQ-10 son con draft on.
SQ-10 + `STRATA_HIP_MOE_I8=1`: pp 1 917@13k · 1 259@84k · counting 144,9 ⇒ réplica del decode
del release en gfx1100 (−6 % vs la afirmación 153,8, con el cuant más pequeño).

## GRE — tanda de cuant (misma config, roles GPU 1)
| cuant | KV | pp@13k | pp@84k | dec@13k | dec@84k | counting |
|---|---|---|---|---|---|---|
| SQ-10 | fp16 | 1 573 | 1 108 | 65,9 | 42,1 | 120,9 |
| SQ-15 | fp8 | 1 495 | 658 | 58,9 | **4,4 (colapso)** | 100,5 |
| GSQ-RCO-IQ3_S | fp8 | 1 335 | 865 | 47,8 | 27,7 | 82,5 |
| UD-IQ3_XXS | fp8 | 1 123 | 771 | 34,2 | 20,4 | 42,0 |

SQ-15 colapsa en 84k: 0,82 GB de expertos en RAM + KV fp8 + draft con la tarjeta llena
(INFERENCIA fuerte; en XT el mismo cuant no colapsa ⇒ problema de residencia, no de cuant).

## knobs probados (SQ-10 XT, MEDICIÓN)
- ACEPTADO `STRATA_HIP_MOE_I8=1`: +6,9 % pp@13k · +4,2 % pp@84k.
- RECHAZADO KV fp8 en XT: −8 % @13k · −18 % profundo (en GRE se usa por espacio, no por velocidad).
- RECHAZADO `STRATA_HIPBLASLT=1` con lib 0.1.69 sin tabla gfx1100 calibrada: −23 % @13k · −16 % @84k.
- RECHAZADO `--turbo` (router tail skip): neutro en prefill, respuestas "differ slightly from exact".
- Auto-fit de colocación (lanzar sin `--vram-experts-gb` explícito): pp@13k 459 vs 1 839 con
  colocación manual en SQ-15 ⇒ −75 % en gfx1100 (coherente con los −20/−36 % de #7032 en otras cards).

## bug observado (HECHO en log)
`serve.server` directo con `"drafting": "auto"` en el config derivaba `--draft off` en el engine
(0.1.70). Con `"auto"` el log mostraba `--draft off` silenciosamente; pasando args explícitos
`--draft dflash2 --draft-beam 1 --draft-adapt` el drafter carga y el counting pasa de 78,3→144,3.

## fuente
Crudo: `raw/strata_inkling_rdna3_20261128/` (engine logs + presets con api_key redimida).
Protocolo y contexto: gaceta Nº1 (llama.cpp fork vs Strata en RDNA3) y ledger interno del laboratorio.
