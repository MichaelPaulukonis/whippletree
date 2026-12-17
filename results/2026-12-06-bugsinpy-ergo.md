# Amazon Ergo 1.0 on the capped BugsInPy set

Runs 2026-12-06 (local; trace ids are UTC 2026-12-07), bead whippletree-x1m. Question: where does Amazon's new open-weights coding model (`amazon/ergo-1.0`, released Dec 2026) land against the 2026-11-12 reviewers? Same 39 cases (`dataset_hash daec940358f0...`), same limits (`max_steps 20`, `token_budget 200000`, `wall_clock_s 300`), one pass (`--repeat 1`), clean tree at `14c483f`. Compare with `2026-11-12-bugsinpy-cheap-vs-frontier.md`.

| Run id | Model | Routing (served by) |
| --- | --- | --- |
| `20261207T015205Z-a47f90` | `openrouter:amazon/ergo-1.0` | `amazon-bedrock` (Amazon Bedrock) |

Pinned to Bedrock because 12 of the 14 OpenRouter hosts for this slug serve mxfp4/fp4 quants. Price on OpenRouter: $1/M input, $3/M output.

## Summary

Other columns copied from the 2026-11-12 runs.

| | Opus 5.5 | Gemini 4 Argon | Mistral Large 4 | Kimi K2.7 Code | Devstral 2512 | **Ergo 1.0** |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | **0.95** (37/39) | 0.82 (32/39) | 0.74 (29/39) | 0.64 (25/39) | 0.54 (21/39) | 0.51 (20/39) |
| Precision | 0.57 | 0.59 | 0.53 | 0.57 | 0.65 | **0.67** |
| F1 | **0.72** | 0.69 | 0.62 | 0.61 | 0.59 | 0.58 |
| Cost (39 cases) | $5.86 | $3.29 | $1.87 | $2.80 | **$0.62** | $2.81 |
| Cost per PR | $0.150 | $0.084 | $0.048 | $0.072 | **$0.016** | $0.072 |
| $/bug found | $0.16 | $0.10 | $0.06 | $0.11 | **$0.03** | $0.14 |
| Tokens/bug found | **35k** | 135k | 213k | 234k | 276k | 402k |
| Stops | done 39 | done 39 | done 37, budget 2 | done 32, budget 7 | done 24, max_steps 13, budget 2 | done 22, budget 17 |
| Tool errors | 2 | 0 | 38 | 1 | 10 | 17 |

PR curve (precision / recall): >= 0.0 0.67 / 0.51, >= 0.5 0.67 / 0.51, >= 0.7 0.69 / 0.51, >= 0.9 0.70 / 0.46.

Recall by kind: deletion 0.33, mixed 0.70, modification 0.46.

## Findings

- **Lowest recall of any model so far: 20/39**, just under Devstral, while costing 4.5x as much. Opus finds nearly twice as many bugs.
- **Cheap per token, not cheap per bug.** $1/$3 per million tokens, but $0.14 per bug found, close to Opus's $0.16.
- **It explores the most of any model.** 402k tokens per bug found, 11x Opus. It hit the 200k cap on 17 of 39 cases, more than every other model combined. This fits the "reasoning before every action" behaviour reported for it.
- **Best precision in the table (0.67), but the confidence scores barely help.** Precision only moves 0.67 -> 0.70 across thresholds, so you can't trade recall for precision with them.
- **17 tool errors**, not investigated (cf. whippletree-ihg for Mistral Large's).

## Token-budget re-run (separate, not merged above)

Same method as the 2026-11-12 re-run: each of the 17 `budget` stops re-run once with `--token-budget 400000`, everything else the same, one run per case in `runs/budget-400k/`. Clean tree at `14c483f` (no `git_dirty` this time). `dataset_hash` differs per run because each run is a single-case set. Each re-run is a fresh sample, so a hit means "found with more room on another try". Total spend $1.78, under a $6 stop-loss.

| Case | Run id | Stop | Tokens | Cost | Found |
| --- | --- | --- | --- | --- | --- |
| `cookiecutter/1` | `20261207T023508Z-aeb333` | done | 391k | $0.10 | **yes** |
| `httpie/4` | `20261207T023605Z-821b9b` | budget | 449k | $0.11 | no |
| `sanic/1` | `20261207T023709Z-0ae6a3` | budget | 439k | $0.09 | no |
| `sanic/3` | `20261207T023803Z-0a444a` | done | 425k | $0.11 | no (1 FP) |
| `tqdm/6` | `20261207T023902Z-1462fe` | budget | 403k | $0.13 | no |
| `thefuck/2` | `20261207T024039Z-b6fe20` | budget | 423k | $0.08 | no |
| `black/2` | `20261207T024205Z-6b5689` | error | - | - | errored: `OSError(63, 'File name too long')` (whippletree-47j) |
| `black/3` | `20261207T024235Z-9cb134` | budget | 437k | $0.10 | no |
| `black/4` | `20261207T024348Z-a53c94` | budget | 440k | $0.11 | no |
| `luigi/5` | `20261207T024511Z-e92435` | budget | 434k | $0.10 | no |
| `luigi/6` | `20261207T024626Z-b729bb` | done | 412k | $0.11 | **yes** |
| `scrapy/3` | `20261207T024745Z-891ec0` | budget | 444k | $0.13 | no |
| `tornado/3` | `20261207T024917Z-b44ecb` | done | 409k | $0.10 | no (1 FP) |
| `tornado/8` | `20261207T025026Z-91d5d2` | done | 428k | $0.11 | **yes** |
| `tornado/9` | `20261207T025133Z-1d0be9` | done | 392k | $0.13 | **yes** |
| `youtube-dl/1` | `20261207T025249Z-cc29e5` | budget | 404k | $0.09 | no |
| `youtube-dl/3` | `20261207T025408Z-557745` | done | 442k | $0.13 | **yes** |

5 of 16 scored cases found. 9 hit the 400k cap again, and every case that finished used 390k+ tokens: given twice the room, Ergo uses all of it. Tokens above 400k on `done` rows are the final submitting call crossing the cap.

If the re-run results replaced the budget stops (for illustration only; mixes caps and samples): Ergo 0.51 -> 0.64 (25/39), level with Kimi. **The cap costs Ergo more than any other model, but even at 400k it stays far behind Opus, and doubling the budget roughly doubles its already-high $/bug.**

## Caveats

- One pass, no variance estimate; differences of a few cases are noise.
- The `black/2` harness error (a tool raising `OSError` instead of returning a tool error) means one case went unscored in the re-run. It is a harness bug, not a model miss.
