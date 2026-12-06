# trace explorer · RTL emu demo

Static demo of xtrace on **XiangShan RTL results only** (Verilator emu, TLMinimalReorderConfig build). No gem5 data.

| slice | runs | data | source text |
|---|---|---|---|
| demo_small (open MIT-licensed workload, 1.94M insts) | `bop` (L2 BOP prefetch on) vs `pfoff` (off) | ChiselDB perfCCT (per-instruction stage cycles) + XSPerf periodic dumps every 20k cycles (miss / mispredict / counters) | included (`demo.c`) |

- Per-instruction miss counts are not in ChiselDB; the miss / mispredict lines come from XSPerf counters per window.
- Warmup 1M instructions (`-W`); the measured interval is the rest of the run.

Live: https://janghoan.github.io/trace-explorer-rtl/

Third-party: uPlot 1.6.30 (MIT), loaded from jsDelivr.
