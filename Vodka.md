# VODKA (`skuza/vodka`) — OCAT Benchmark Report

**Hardware & Profile:** NVIDIA GeForce RTX 3060 Ti (8 GB VRAM) · AMD Ryzen 5 3600 · 32 GB DDR4 2667 MT/s (ASRock B450M Steel Legend, BIOS `10.70`) · Windows 11 Pro 26H2 · NVIDIA Driver `621.47` (`r621_44`)  
**Settings:** `2560x1440` (1440p) · Xbox Series X Profile (**RT ON**) · **DLSS Quality** · 5-minute OCAT captures  
**Current Score (0–120):** **70 / 120** (`0.7.0`, OCAT confirmed on `2026-12-13`) — Performance `25/35` · Memory `18/25` · Stability `19/20` · Visuals `8/20` · Bonus `0/20`

---


*Single best 5-minute run per version. All runs captured at `2560x1440`, Series X RT ON, DLSS Quality.*

| Build | Avg FPS | Median FPS | 1% Low (`p99`) | 0.1% Low (`p99.9`) | `>100 ms` | `>200 ms` | `>500 ms` | Max FT | GPU RenderComplete |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`v0.7.7`** *(DDR4 3000)* | **23.66** | **24.60** | **11.38** (`76.38 ms`) | **8.47** (`101.44 ms`) | **8 (`0.11%`)** | **0** | **0** | **125.55 ms** | **18.46 ms** (med `17.82 ms`) |
| `v0.7.0` *(DDR4 2667)* | 20.10 | 20.64 | 8.49 (`87.3 ms`) | 4.63 (`351.4 ms`) | 33 (`0.5%`) | 4 | 0 | >200 ms | 34.1 ms |

---


- **Sustained 1s Peak FPS:** `30.40 FPS` (31 frames at sec 290; max sliding 1s window: `31 FPS`).
- **Minute-by-Minute Stability:** Min 1 `21.79 FPS` (`RC 19.0 ms`) → Min 2 `24.36 FPS` (`RC 19.9 ms`) → Min 3 `21.96 FPS` (`RC 18.9 ms`) → Min 4 `23.07 FPS` (`RC 20.7 ms`) → Min 5 `27.13 FPS` (`RC 14.5 ms`). Zero 8 GB VRAM degradation across the full 5-minute run.
- **Visuals:** Significant visual improvement over `v0.7.0` — image quality is now comparable to Clancy while maintaining much higher framerate and frametime consistency.
