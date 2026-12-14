# PolyStrata Community Benchmark — RX 5700 XT + Qwen4-35B-A3B

> **Submitted upstream:** [Niko1221/Strata#9723](https://github.com/Niko1221/Strata/pull/9723)

## Hardware

| Component | Detail |
|-----------|--------|
| **GPU** | AMD Radeon RX 5700 XT (8 GB VRAM, gfx1010) |
| **CPU** | AMD Ryzen 5 3600 (6 cores, 12 threads) |
| **RAM** | 31.3 GiB |
| **OS** | Manjaro Linux 7.3.4 |
| **Engine** | PolyStrata / Strata 0.1.66 |

## Model

- **Qwen4-35B-A3B UD-IQ4_XS** (Unsloth)
- Context: 65,536 tokens
- Thinking off, temperature 0

## Results (medians, 3 runs each)

| Test | Decode tok/s | Prompt tok/s | TTFT |
|------|-------------|-------------|------|
| Short chat | **50.6** (43.9–70.7) | — | 0.61s |
| 4K prompt | — | **522.9** (508.6–524.2) | 7.72s |
| 16K prompt | — | **512.5** (393.0–538.8) | 31.38s |
| Agent session | **53.0** (46.0–60.9) | — | 7.37s |

- **Agent cache hit:** 69.1%
- **Total suite time:** 286s

## Files

| File | Description |
|------|-------------|
| `bench-results/.../README.md` | Full benchmark report (hardware, method, results table) |
| `bench-results/.../results.json` | Per-request raw data (tokens, timings, errors) |

## How to reproduce

```bash
# With a PolyStrata server running on port 8080:
python terminal/tools/strata_bench.py --url http://127.0.0.1:8080
```

See the [full report](bench-results/2026-12-14-community-rx-5700-xt-qwen4-35b-a3b-ud-iq4-xs/README.md) for method details and limitations.

---

*Benchmark run on 2026-12-14. Speed only — no correctness check was performed.*