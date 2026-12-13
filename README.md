### Test Environment

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 5 3600 |
| GPU | NVIDIA GeForce RTX 3060 Ti 8 GB |
| RAM | 32 GB 2666 MHz |
| OS | Windows 11 |
| Resolution | 1440p |
| Console profile | Xbox Series X (RT ON) |
| Upscaler | DLSS Quality |
| Driver | 621.47 |
| OS | Windows 11 26H2  |


Traking: 
Clancy-larp
LarpCity
Darner

## Current Scoreboard (0–120)

| Rank | Port | Latest Verified Build | Score (0–120) | Breakdown (Perf / Mem / Stab / Vis + Bonus) | Status |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **#1** | `ka1qux/clancy-larp` | **v1.8.3** | **75 / 120** | 20/35 · 19/25 · 19/20 · 17/20 + 0/20 | OCAT confirmed (`2026-12-13`) |
| **#2** | `skuza/vodka` | **v0.7.0** | **70 / 120** | 25/35 · 18/25 · 19/20 · 8/20 + 0/20 | OCAT confirmed (`2026-12-13`) |
| **#3** | `gamingwithhomie69/larpcity` | **v1.3.1** | **67 / 120** | 19/35 · 17/25 · 16/20 · 15/20 + 0/20 | OCAT confirmed (`2026-12-11`) |
| **#4** | `TrustNo1/Darner` | **v2026.12.13.01** | **66 / 120** | 17/35 · 17/25 · 18/20 · 14/20 + 0/20 | Anchored on `.10.03` OCAT; awaiting fresh OCAT |

## Key OCAT Anchors (2560x1440, Xbox Series X RT ON, DLSS Quality)

- **VODKA `0.7.0` (`2026-12-13`):** **20.10 FPS avg** (raw FPS record), **20.64 FPS med**, **8.49 FPS 1% low** (`p99 87.3 ms`), **4.63 FPS 0.1% low** (worst `351.4 ms`, `0` >500 ms), **0.5% >100 ms**, GPU `34.1 ms`, sustained peak **28.41 FPS** (1s) — major visual fidelity trade-offs.
- **Clancy `1.8.3` (`2026-12-13`, Pipeline Wait Off):** **15.64 FPS avg**, **16.49 FPS med**, **5.11 FPS 1% low** (`p99 124.3 ms`), **1.95 FPS 0.1% low** (worst `596.9 ms`), **3.4% >100 ms**, GPU `45.2 ms`, sustained peak **26.91 FPS** (1s) — best overall balance & visual fidelity.
- **LarpCity `v1.3.1` (`2026-12-11`):** **15.31 FPS avg**, **16.49 FPS med**, **4.03 FPS 1% low** (`p99 168.3 ms`), **1.94 FPS 0.1% low** (worst `614.3 ms`), **5.7% >100 ms**, GPU `39.1 ms` (texture/shadow flicker still present).
- **Darner `v2026.12.10.03` (`2026-12-10`):** **14.35 FPS avg**, **15.85 FPS med**, **3.75 FPS 1% low** (`p99 194.8 ms`), **2.25 FPS 0.1% low** (worst `571.7 ms`), **7.4% >100 ms**, GPU `43.0 ms` (flicker present; `.13.01` untested).
### How the 0–120 Scoring System Works

All scores are strictly anchored to real OCAT frametime logs and in-game visual checks on the hardware above (scores are never inflated by changelog claims alone).

- **Base Score (`0–100`)** — represents achieving a **locked 30 FPS at 1440p (Xbox Series X profile, RT ON) with DLSS Quality** and Series X-equivalent texture/LOD fidelity:
  - **GPU/CPU Performance (`0–35`):** Average/median FPS, `p95`/`p99`, `1% Low`, `GPU RenderComplete` time, and percentage of frames >100 ms toward a locked 30 FPS (DLSS Quality) target.
  - **Memory Management (`0–25`):** 8 GB VRAM and 32 GB RAM residency without multi-second stalls, FPS collapse, or texture thrashing.
  - **Stability & Shaders (`0–20`):** Crash-free sessions, shader cache rebuild impact, and compilation behavior on a 6-core CPU (Ryzen 5 3600).
  - **Visuals & LOD Fidelity (`0–20`):** Image accuracy compared to Xbox Series X at 1440p. `20/20` is reserved for zero visual artifacts (no texture/shadow flickering) and no degraded medium/far draw distance on NVIDIA.
- **Bonus Tier 1 (`101–110`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Performance** (no Frame Generation).
- **Bonus Tier 2 (`111–120`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Quality** (no Frame Generation).
