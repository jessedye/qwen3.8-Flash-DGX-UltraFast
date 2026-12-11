# Qwen3.8-Flash-Next 1M (UltraFast) vs Qwen4-35B-A3B on GB10 (2026-12-11)

Empirical comparison on identical ASUS Ascent GX10 (NVIDIA GB10, SM 12.1, 121 GiB unified RAM, DGX OS 7.6, Driver `580.178.04`, CUDA `13.0`) evaluating the 1M-context Swift 1.5 Qwen3.8-Flash-Next UltraFast vLLM stack (`3×1M` INT4 KV, YaRN 4×) against six Qwen4-35B-A3B serving stacks (`Basalt v0.7.3` MXFP8/NVFP4, `vLLM nightly` FP8 + MTP3, `SGLang qwen4` FP8 + MTP/DFlash2, `llama.cpp` SM121a GGUF `UD-Q4_K_XL`).

## Key Findings

| Benchmark | **Qwen3.8-Flash-Next Swift 1M (UltraFast vLLM)** | **Qwen4-35B-A3B (Basalt v0.7.3 MXFP8 1M)** | **Qwen4-35B-A3B (vLLM nightly FP8 1M)** |
|---|---:|---:|---:|
| Active / Total Parameters | ~6B / ~125B | 3B / 35B | 3B / 35B |
| Single-stream decode (`short-c1`) | 61.2 tok/s | **102.4 tok/s** | 51.5 tok/s |
| Thinking decode (`think-c1`) | 42.9 tok/s | **99.9 tok/s** | 47.9 tok/s |
| 128k cold prefill (8/8+rot) | 68.1s (1,976 t/s) | **25.8s (5,305 t/s)** | 44.5s (3,063 t/s) |
| **1M (`1.03M–1.05M` tok) cold prefill** | ~883s (~1,184 t/s) PASS | **450.5s (2,294 t/s) PASS** | **418.7s (2,472 t/s) PASS** |
| **LiveCodeBench v6 Hard-12 (×2 = 24)** | **15/24 (62.5%, 9/12 pass@2)** | 8/24 (33.3%, 5/12 pass@2) | 7/24 (29.2%, 4/12 pass@2) |
| Tier-1 SWE (`ledger_scheduler`, 5 harnesses) | 5/5 (63s–120s) | **5/5 (26s–67s, 1.57×–3.53× faster)** | — |
| Tier-2 HARD SWE (`mini_mvcc`, 14+6 hidden, 5 harnesses) | 5/5 (269s–600s) | **5/5 (114s–306s, 1.04×–4.61× faster)** | — |

## Takeaway

- **Keep Qwen3.8-Flash-Next UltraFast 1M for deep algorithmic reasoning and complex architecture:** its ~125B/6B capacity nearly doubles Qwen4-35B-A3B on LiveCodeBench v6 Hard-12 (`62.5%` vs `33.3%`, `9/12` vs `5/12` pass@2).
- **Pair with Qwen4-35B-A3B (Basalt MXFP8, 1M) on a second Spark for fast daily SWE:** matches 100% accuracy on multi-file SWE + unseen holdouts at 1.57×–4.61× faster wall time and 2.0× faster 1M prefill.
- Full 6-engine data, NVFP4 vs MXFP8 SWE ablation, and systemd deployment: [`jessedye/dgx-spark-setup/docs/qwen4-35b-a3b-evaluation-20261211.md`](https://github.com/jessedye/dgx-spark-setup/blob/main/docs/qwen4-35b-a3b-evaluation-20261211.md).
