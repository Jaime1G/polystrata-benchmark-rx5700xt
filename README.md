# PolyStrata Community Benchmark — RX 5700 XT + Qwen4-35B-A3B

> **Submitted upstream:** [Niko1221/Strata#9723](https://github.com/Niko1221/Strata/pull/9723)

## Hardware

| Component | Detail |
|-----------|--------|
| **GPU** | AMD Radeon RX 5700 XT (8 GB VRAM, gfx1010) |
| **CPU** | AMD Ryzen 5 3600 (6 cores, 12 threads) |
| **RAM** | 31.3 GiB |
| **OS** | Manjaro Linux 7.3.4 |
| **Engine** | PolyStrata / Strata 0.1.66 (HIP/ROCm 10.2.0) |

## Model

- **Qwen4-35B-A3B UD-IQ4_XS** (Unsloth)
- Context: 65,536 tokens
- Thinking off (speed suite), temperature 0

---

## Speed Results (medians, 3 runs each)

### Quick benchmark (`strata_bench.py`)

| Test | Decode tok/s | Prompt tok/s | TTFT |
|------|-------------|-------------|------|
| Short chat | **50.6** (43.9–70.7) | — | 0.61s |
| 4K prompt | — | **522.9** (508.6–524.2) | 7.72s |
| 16K prompt | — | **512.5** (393.0–538.8) | 31.38s |
| Agent session | **53.0** (46.0–60.9) | — | 7.37s |

Agent cache hit: **69.1%** · Suite time: 286s

### Long benchmark (`strata_bench.py --long`)

| Test | Decode tok/s | Prompt tok/s | TTFT |
|------|-------------|-------------|------|
| Short chat | 49.7 (44.3–68.1) | — | 0.64s |
| 4K prompt | — | 512.1 (511.8–512.4) | 7.88s |
| 16K prompt | — | 523.2 (510.6–552.1) | 30.73s |
| **32K prompt** | — | **548.3** (482.6–565.7) | **58.55s** |
| Agent session | 53.3 (41.4–61.3) | — | 7.49s |

### Standard protocol (`strata bench run --suite standard-v1`)

| Case | Prompt tok/s | Decode tok/s | TTFT | Total |
|------|-------------|-------------|------|-------|
| Short | n/a | 52.2 (51.1–52.7) | 0.66s | 10.4s |
| 4K prompt | 501.7 (500.7–505.4) | 52.2 (46.9–56.4) | 8.14s | 17.9s |
| 16K prompt | 535.6 (534.2–537.6) | 49.6 (47.3–50.1) | 30.60s | 40.8s |

Sanity checks: **10/12 passed** (instruction 3/4, retrieval 3/4, tool calls 4/4).
Status: nonconforming (no git commit — not a checkout).

---

## Correctness — Needle-in-a-Haystack (9/9 found ✅)

| Length | Depth 10% | Depth 50% | Depth 90% |
|--------|-----------|-----------|-----------|
| 4K tokens | ✅ | ✅ | ✅ |
| 16K tokens | ✅ | ✅ | ✅ |
| 32K tokens | ✅ | ✅ | ✅ |

The model recalls hidden keywords at any position in the context up to 32K tokens.

---

## Files

| Folder | Contents |
|--------|----------|
| `bench-results/2026-12-14-community-rx-5700-xt-qwen4-35b-a3b-ud-iq4-xs/` | Quick benchmark report + raw data |
| `bench-results/2026-12-14-long-rx-5700-xt-qwen4/` | Long benchmark (32K) + needle results |
| `bench-results/2026-12-14-standard-v1-rx-5700-xt-qwen4/` | Standard protocol v1 report + outputs + provenance |

## How to reproduce

```bash
# With a PolyStrata server running on port 8080:
python terminal/tools/strata_bench.py --url http://127.0.0.1:8080 --long
python terminal/tools/needle_bench.py --url http://127.0.0.1:8080 --lengths 4k,16k,32k --depths 10,50,90
strata bench run --url http://127.0.0.1:8080 --suite standard-v1
```

---

*Benchmark run on 2026-12-14. Speed and recall measured; no image/vision tests.*