# Ternary Bonsai 27B (local) on the capped BugsInPy set

Run 2026-12-17 23:56 to 2026-12-18 09:18 local (trace id is UTC 2026-12-18), bead whippletree-2a4. Question: is PrismML's Ternary Bonsai 27B, a ~7GB ternary (PQ2_0) quant of Qwen3.6-27B, usable as a local reviewer on a laptop? This is about the small quant itself, not a proxy for full-precision Qwen. Same 39 cases (`dataset_hash daec940358f0...`), same `max_steps 20` and `token_budget 200000`, temperature 0, one pass, at `65b3aa6`. **`wall_clock_s` is 1800, not 300** (see Caveats). Compare with `2026-12-06-bugsinpy-ergo.md` and `2026-11-12-bugsinpy-cheap-vs-frontier.md`.

| Run id | Model | Served by |
| --- | --- | --- |
| `20261218T045635Z-c98519` | `ollama:bonsai-27b` | local `llama-server` (PrismML llama.cpp fork) via `OLLAMA_HOST=localhost:8080` |

## Setup

- Hardware: M3 Pro MacBook Pro, 18GB, on AC, lid open, Docker/Chrome/VS Code/Ollama closed.
- Model file `Ternary-Bonsai-27B-PQ2_0.gguf` from `prism-ml/Ternary-Bonsai-27B-gguf`. Stock llama.cpp and Ollama can't load PQ2_0, so this uses PrismML's fork.
- Server: `llama-server -ngl 99 -c 32768 -np 1 -fa on -ctk q8_0 -ctv q8_0 --jinja --load-mode none --cache-ram 0 --reasoning-budget 4096`.
  - `--reasoning-budget 4096` caps thinking. Without it, temp-0 runs hit the openai client's 10-min request timeout repeatedly (likely reasoning loops; unverified, truncated output isn't logged).
  - `--cache-ram 0` disables llama-server's host-RAM prompt cache (default 8 GiB). Without it a first attempt grew past the 18GB budget and a memory-pressure watchdog killed the server after 5 cases (run `20261218T034615Z-c36072`, discarded). Prefix reuse within the single slot still works.
- Speed: ~14 tok/s generation, 60-90 tok/s prompt processing. Server footprint 9.5GB flat; memory pressure level 1-2, no watchdog kills.
- **Wall time: 9h22m for 39 cases, ~14.4 min per case.** 406k output tokens at 14 tok/s is ~8h of that: generation dominates.
- The Ollama provider can't read context length from llama-server, so prompt truncation past 32k would go undetected.

## Summary

Other columns copied from earlier runs (all OpenRouter, `wall_clock_s 300`). The harness counts wall-clock timeouts as errored and leaves them out of recall; budget stops in the other runs count as misses. The "/39" row counts Bonsai's 6 timeouts as misses, which is the fair comparison.

| | Opus 5.5 | Gemini 4 Argon | Kimi K2.7 Code | Devstral 2512 | Ergo 1.0 | **Bonsai 27B** |
| --- | --- | --- | --- | --- | --- | --- |
| Recall (harness, errored excluded) | 0.95 | 0.82 | 0.64 | 0.54 | 0.51 | 0.58 (19/33) |
| Recall /39 | **0.95** (37/39) | 0.82 (32/39) | 0.64 (25/39) | 0.54 (21/39) | 0.51 (20/39) | 0.49 (19/39) |
| Precision | 0.57 | 0.59 | 0.57 | 0.65 | 0.67 | **0.74** |
| F1 (harness) | **0.72** | 0.69 | 0.61 | 0.59 | 0.58 | 0.65 |
| Cost (39 cases) | $5.86 | $3.29 | $2.80 | $0.62 | $2.81 | $0 (electricity) |
| Tokens/bug found | **35k** | 135k | 234k | 276k | 402k | 161k |
| Stops | done 39 | done 39 | done 32, budget 7 | done 24, max_steps 13, budget 2 | done 22, budget 17 | done 32, timeout 6, no_submit 1 |
| Tool errors | 2 | 0 | 1 | 10 | 17 | 1 |

PR curve: flat at P 0.74 / R 0.58 across all thresholds (confidence scores carry no signal).

Recall by kind: deletion 0.00 (0/2 scored, tornado/9 timed out too), mixed 0.44, modification 0.68.

## Findings

- **Roughly Ergo/Devstral territory on recall (19/39), from a 7GB file on a laptop, for free.** It found as many bugs as Ergo 1.0 minus one, with the best precision in the table.
- **Precise because it's terse.** Only 7 false positives across 39 cases. Several `done` cases submitted no findings at all (httpie/3, thefuck/3, black/2, black/3, fastapi/8, youtube-dl/2): it misses rather than guesses.
- **Slow is the real cost.** ~14 min per PR on this machine. Fine for an overnight batch, not for interactive review. 6 cases ran out the 30-min cap mid-exploration (httpie/4, sanic/1, tqdm/6, black/4, fastapi/7, tornado/9); at the standard 300s cap most of the 39 would time out.
- **Hits come early.** 10 of the 19 found cases took 1-2 steps; misses tend to be long explorations (black/1 used all 20 steps, sanic/5 18 steps, both one FP).
- **Tool calling is solid** under `--jinja`: 1 tool error, 0 parse failures, 1 `no_submit` (tornado/8).
- **Getting it to run took real tuning**: thinking cap, prompt-cache off, low-memory KV flags, everything else closed. Defaults froze the laptop or crashed the server.

## Caveats

- **Different wall-clock cap (1800s vs 300s).** Necessary at this speed, but it means timeouts here aren't comparable to anything in the other runs, which never hit the 300s cap. Use the /39 row.
- One pass, no variance estimate; differences of a few cases are noise.
- Thinking capped at 4096 tokens; uncapped behaviour wasn't measured beyond the first failed attempt. Card sampling (temp 0.7 / top-p 0.95 / top-k 20) not tried; temp 0 kept for comparability.
- `git_dirty` is set only because of untracked `.vscode/` and `context/`; no tracked changes.
- Hardware-bound numbers: speed and the 1800s cap are specific to an M3 Pro 18GB.
