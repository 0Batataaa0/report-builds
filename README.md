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

## Top 4 Scoreboard (0–120 | 1440p Series X RT ON, DLSS Quality)

| Rank | Port | Latest Release | OCAT Anchor | Perf (35) | Mem 8GB (25) | Stab/Shaders (20) | Visual (20) | 60 FPS Bonus (20) | Total |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | **ka1qux/clancy-larp** | `v1.9.1` | `v1.9.1` | 18 | 19 | 19 | 17 | 0 | **73 / 120** |
| 2 | **skuza-oss/vodka** | `v0.7.5` | `v0.7.0` | 25 | 18 | 19 | 8 | 0 | **70 / 120** |
| 3 | **gamingwithhomie69/larpcity** | `v1.3.1-rc.3` | `v1.3.1` | 19 | 17 | 16 | 15 | 0 | **67 / 120** |
| 4 | **TrustNo1/Darner** | `v2026.12.14.08` | `v2026.12.13.01` | 14 | 10 | 15 | 15 | 0 | **54 / 120** |

## Key OCAT Anchors (5-Min Captures, 2560x1440, Series X RT ON, DLSS Quality)

| Port | Build | Avg FPS | Median FPS | 1% Low (p99 FT) | 0.1% Low | >100 ms | GPU RenderComplete | Notes |
| :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| **VODKA** | `v0.7.0` | **20.10** | 20.64 | **8.49** (87.3 ms) | 4.63 | **0.5%** (33) | 34.1 ms | Fastest, severe visual trade-offs (blur, low-res shadows, road streaming lag) |
| **LarpCity** | `v1.3.1` | 15.31 | 16.49 | 4.03 (168.3 ms) | 1.94 | 5.7% (262) | 39.1 ms | Texture/shadow flicker remains |
| **Clancy** | `v1.9.1` | 14.27 | 14.60 | 3.75 (126.7 ms) | 1.28 | 2.4% (101) | 56.7 ms | DLSS 310.9.16; no VRAM collapse, fewer >100 ms spikes vs 1.8.3, some low-res interior textures |
| **Darner** | `v2026.12.13.01` | 11.55 | 15.04 | 1.17 (672.5 ms) | 0.57 | 7.4% (257) | 61.0 ms | Flicker fixed, collapses to <2 FPS in Min 5 on 8 GB VRAM |


### How the 0–120 Scoring System Works

All scores are strictly anchored to real OCAT frametime logs and in-game visual checks on the hardware above (scores are never inflated by changelog claims alone).

- **Base Score (`0–100`)** — represents achieving a **locked 30 FPS at 1440p (Xbox Series X profile, RT ON) with DLSS Quality** and Series X-equivalent texture/LOD fidelity:
  - **GPU/CPU Performance (`0–35`):** Average/median FPS, `p95`/`p99`, `1% Low`, `GPU RenderComplete` time, and percentage of frames >100 ms toward a locked 30 FPS (DLSS Quality) target.
  - **Memory Management (`0–25`):** 8 GB VRAM and 32 GB RAM residency without multi-second stalls, FPS collapse, or texture thrashing.
  - **Stability & Shaders (`0–20`):** Crash-free sessions, shader cache rebuild impact, and compilation behavior on a 6-core CPU (Ryzen 5 3600).
  - **Visuals & LOD Fidelity (`0–20`):** Image accuracy compared to Xbox Series X at 1440p. `20/20` is reserved for zero visual artifacts (no texture/shadow flickering) and no degraded medium/far draw distance on NVIDIA.
- **Bonus Tier 1 (`101–110`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Performance** (no Frame Generation).
- **Bonus Tier 2 (`111–120`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Quality** (no Frame Generation).
