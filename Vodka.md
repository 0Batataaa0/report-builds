# VODKA (`skuza/vodka`) — OCAT Benchmark Report

**Hardware & Profile:** NVIDIA GeForce RTX 3060 Ti (8 GB VRAM) · AMD Ryzen 5 3600 · 32 GB DDR4 2667 MT/s (ASRock B450M Steel Legend, BIOS `10.70`) · Windows 11 Pro 26H2 · NVIDIA Driver `621.47` (`r621_44`)  
**Settings:** `2560x1440` (1440p) · Xbox Series X Profile (**RT ON**) · **DLSS Quality** · 5-minute OCAT captures  
**Current Score (0–120):** **70 / 120** (`0.7.0`, OCAT confirmed on `2026-12-13`) — Performance `25/35` · Memory `18/25` · Stability `19/20` · Visuals `8/20` · Bonus `0/20`

---

## Version History (`0.7.0`)

*Single best 5-minute run per version. All runs captured at `2560x1440`, Series X RT ON, DLSS Quality.*

| Version | Date | Frames | Avg FPS (ms) | Med FPS | 1% Low (p99) | 0.1% Low (Worst) | GPU RenderComplete | >100 ms | >200 ms | >500 ms | OCAT Log |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **0.7.0** | 2026-12-13 | 6,031 | **20.10 (49.8)** | **20.64** | **8.49 (87.3 ms)** | **4.63 (351.4 ms)** | **34.1 ms** | **0.5% (33)** | **4** | **0** | [OCAT-vodka.exe-2026-12-13T150053.csv](LINK_CSV_VODKA_0_7_0) |

---

## Known Visual, Streaming & Gameplay Issues (RTX 3060 Ti 8 GB)

Observed in gameplay on `0.7.0` at `1440p` Series X profile (RT ON):

- **Severe near-field texture blur:** Textures turn blurry just a few meters away from the camera, degrading well before medium draw distance.
- **High-speed driving stutters:** Noticeable hitches when driving at high speed across the map.
- **Delayed road texture streaming:** Slow road surface texture loading / pop-in while driving fast.
- **Low-resolution shadows:** Shadows render noticeably lower resolution than Xbox Series X fidelity.
- **Lower-resolution initial save-loading screens:** Even the initial save-loading screens appear to render at a lower resolution compared to other builds/ports.
- **Green outlines / missing shadow rendering:** Some objects—such as trees and the water-to-ground shoreline—display a green outline/fringe, as if shadows are not rendering properly.
- **Heavy aliasing on power lines and fences:** Overhead utility wires and fences show severe aliasing/shimmering, noticeably worse than any other build tested so far.

---

## Test Notes

- **`0.7.0` (`2026-12-13`):** Fastest raw performance and cleanest frametime curve tested so far (**20.10 FPS avg**, **8.49 FPS 1% low**, **0.5% >100 ms**, **0 spikes >500 ms**, worst spike **351.4 ms**, sustained 1s peak **28.41 FPS**). GPU time stayed flat across all 5 minutes (`30.8–36.5 ms`), finishing Minute 5 at **21.26 FPS** with zero frames >100 ms. However, visual fidelity is significantly below Series X parity (aggressive near-range texture blur, low-res shadows, severe aliasing on wires/fences, green outlines on trees/water edges), which heavily caps its 0–120 score.
