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


## Current Top 4 Scoreboard (0–120 Scale)

> Target baseline (`0–100`): Locked 30 FPS at `2560x1440` (Xbox Series X profile, RT ON, DLSS Quality) on RTX 3060 Ti 8 GB + Ryzen 5 3600 + 32 GB DDR4.  
> Bonus (`101–110`): Locked 60 FPS with DLSS Performance (no FG). Bonus (`111–120`): Locked 60 FPS with DLSS Quality (no FG).

| Rank | Port | Latest Release | OCAT Anchor | Score | Perf (35) | Mem (25) | Stab (20) | Visual (20) | 60 FPS (20) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **VODKA** (`skuza-oss/vodka`) | `v0.7.7` | `v0.7.7` | **86 / 120** | 28 | 22 | 20 | 16 | 0 |
| **2** | **Clancy** (`ka1qux/clancy-larp`) | `v1.9.5` | `v1.9.1` | **73 / 120** | 18 | 19 | 19 | 17 | 0 |
| **3** | **LarpCity** (`gamingwithhomie69/larpcity`) | `v1.3.1-rc.3` | `v1.3.1` | **67 / 120** | 19 | 17 | 16 | 15 | 0 |
| **4** | **Darner** (`TrustNo1/Darner`) | `v2026.12.16.03` | `v2026.12.13.01` | **54 / 120** | 14 | 10 | 15 | 15 | 0 |

## Key OCAT Anchors (`2560x1440`, Series X RT ON, DLSS Quality, 5-min captures)

| Port / Build | Avg FPS | Median FPS | 1% Low (`p99`) | 0.1% Low (`p99.9`) | `>100 ms` | `>200 / >500 ms` | GPU RenderComplete | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VODKA `v0.7.7`** *(DDR4 3000)* | **23.66** | **24.60** | **11.38** (`76.38 ms`) | **8.47** (`101.44 ms`) | **8 (`0.11%`)** | **0 / 0** | **18.46 ms** | Major visual upgrade (now close to Clancy); zero VRAM decay (`max 125.55 ms`). |
| **Clancy `v1.9.1`** *(DLSS 310.9.16)* | 14.27 | 14.60 | 3.75 (`126.7 ms`) | 1.28 (`601.6 ms`) | 101 (`2.4%`) | 18 / 6 | 56.7 ms | No 8 GB VRAM collapse; minor low-res textures remain (rugs/sofa). |
| **LarpCity `v1.3.1`** | 15.31 | 16.49 | 4.03 (`168.3 ms`) | 1.94 (`614.3 ms`) | 262 (`5.7%`) | 24 / — | 39.1 ms | Texture/shadow flicker remains. |
| **Darner `v2026.12.13.01`** | 11.55 | 15.04 | 1.17 (`672.5 ms`) | 0.57 (`2244.9 ms`) | 257 (`7.4%`) | 111 / 84 | 61.0 ms | Flicker fixed, but 8 GB VRAM saturation collapses Min 5 to `<2 FPS`. |



### How the 0–120 Scoring System Works

All scores are strictly anchored to real OCAT frametime logs and in-game visual checks on the hardware above (scores are never inflated by changelog claims alone).

- **Base Score (`0–100`)** — represents achieving a **locked 30 FPS at 1440p (Xbox Series X profile, RT ON) with DLSS Quality** and Series X-equivalent texture/LOD fidelity:
  - **GPU/CPU Performance (`0–35`):** Average/median FPS, `p95`/`p99`, `1% Low`, `GPU RenderComplete` time, and percentage of frames >100 ms toward a locked 30 FPS (DLSS Quality) target.
  - **Memory Management (`0–25`):** 8 GB VRAM and 32 GB RAM residency without multi-second stalls, FPS collapse, or texture thrashing.
  - **Stability & Shaders (`0–20`):** Crash-free sessions, shader cache rebuild impact, and compilation behavior on a 6-core CPU (Ryzen 5 3600).
  - **Visuals & LOD Fidelity (`0–20`):** Image accuracy compared to Xbox Series X at 1440p. `20/20` is reserved for zero visual artifacts (no texture/shadow flickering) and no degraded medium/far draw distance on NVIDIA.
- **Bonus Tier 1 (`101–110`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Performance** (no Frame Generation).
- **Bonus Tier 2 (`111–120`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Quality** (no Frame Generation).
