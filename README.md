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

### Top 3 Scoreboard (0–120 Scale)

**Test System & Target:** RTX 3060 Ti 8 GB, Ryzen 5 3600, 32 GB DDR4 RAM — `2560x1440` (1440p), Xbox Series X profile (**RT ON**), **DLSS Quality**, 5-minute OCAT captures (pure `2560x1440` `Hardware Composed: Independent Flip` frames).

| Rank | Project & Build | GPU/CPU (0–35) | Memory 8 GB VRAM (0–25) | Stability & Shaders (0–20) | Visuals & LOD (0–20) | Bonus (0–20) | Total (0–120) |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **1** | **ka1qux/clancy-larp** (`v1.7.2`) | 20 | 19 | 19 | 16 | 0 | **74 / 120** |
| **2** | **gamingwithhomie69/larpcity** (`v1.3.1-rc.3`) | 17 | 16 | 16 | 15 | 0 | **64 / 120** |
| **3** | **TrustNo1/Darner** (`v2026.12.10.05`) | 17 | 17 | 17 | 12 | 0 | **63 / 120** |

**Key OCAT Anchors (1440p, Series X RT ON, DLSS Quality):**
- **Clancy `v1.7.2` :** `15.09 FPS` avg | `144.9 ms` p99 (record) | `5.22 FPS` 1% Low (record) | `403.9 ms` worst spike (0 frames >500 ms) | `43.5 ms` GPU | `5.2%` >100 ms (`v1.7.1` peak avg: `15.31 FPS` / `37.1 ms` GPU) — texture/shadow flickering fixed; medium/far view distance LOD and some low-res shadows remain.
- **LarpCity `v1.3.1-rc.3` (Run #2):** `14.85 FPS` avg | `206.2 ms` p99 | `39.3 ms` GPU | `8.5%` >100 ms — texture/shadow flickering, low medium/far LOD, and some low-res shadows persist.
- **Darner `v2026.12.10.03`:** `14.35 FPS` avg | `194.8 ms` p99 | `43.0 ms` GPU | `7.4%` >100 ms — huge 3.5x jump on the rebuilt core, but texture/shadow flickering, low medium/far LOD, and some low-res shadows persist.

---

### How the 0–120 Scoring System Works

All scores are strictly anchored to real OCAT frametime logs and in-game visual checks on the hardware above (scores are never inflated by changelog claims alone).

- **Base Score (`0–100`)** — represents achieving a **locked 30 FPS at 1440p (Xbox Series X profile, RT ON) with DLSS Quality** and Series X-equivalent texture/LOD fidelity:
  - **GPU/CPU Performance (`0–35`):** Average/median FPS, `p95`/`p99`, `1% Low`, `GPU RenderComplete` time, and percentage of frames >100 ms toward a locked 30 FPS (DLSS Quality) target.
  - **Memory Management (`0–25`):** 8 GB VRAM and 32 GB RAM residency without multi-second stalls, FPS collapse, or texture thrashing.
  - **Stability & Shaders (`0–20`):** Crash-free sessions, shader cache rebuild impact, and compilation behavior on a 6-core CPU (Ryzen 5 3600).
  - **Visuals & LOD Fidelity (`0–20`):** Image accuracy compared to Xbox Series X at 1440p. `20/20` is reserved for zero visual artifacts (no texture/shadow flickering) and no degraded medium/far draw distance on NVIDIA.
- **Bonus Tier 1 (`101–110`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Performance** (no Frame Generation).
- **Bonus Tier 2 (`111–120`, `+10 pts`):** Reaching a **locked 60 FPS at 1440p Series X (RT ON) with DLSS Quality** (no Frame Generation).
