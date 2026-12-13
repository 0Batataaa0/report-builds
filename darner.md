| Metric | Darner v2026.12.08.01 | Darner v2026.12.10.03 | Darner v2026.12.13.01 | 12.13.01 vs 12.10.03 |
|---|---:|---:|---:|---:|
| Average FPS | 4.07 FPS (246.0 ms) | **14.35 FPS (69.7 ms)** | 11.55 FPS (86.6 ms) | -19.5% |
| Median FPS | 7.35 FPS (136.1 ms) | **15.85 FPS (63.1 ms)** | 15.04 FPS (66.5 ms) | -5.1% |
| 1% Low / p99 | 0.18 FPS (3997.3 ms) | **3.75 FPS (194.8 ms)** | 1.17 FPS (672.5 ms) | -68.8% / +245.2% ms |
| 0.1% Low / worst spike | 0.14 FPS (7660.0 ms) | **2.25 FPS (571.7 ms)** | 0.57 FPS (2244.9 ms) | -74.7% / +292.7% ms |
| GPU Time (RenderComplete) | 168.6 ms | **43.0 ms** | 61.0 ms | +41.9% |
| Frames > 100 ms (<10 FPS) | 85.2% (1038) | **7.4% (318)** | 7.4% (257) | 0.0 pp (Min 5: 100%, 84 >500 ms) |

Darner v2026.12.08.01: [OCAT-darner-v2026.12.08.01.exe-2026-12-09T152131.csv](https://github.com/user-attachments/files/36179846/OCAT-darner-v2026.12.08.01.exe-2026-12-09T152131.csv)

Darner v2026.12.10.03: [OCAT-darner-v2026.12.10.03.exe-2026-12-10T142424.csv](https://github.com/user-attachments/files/36179806/OCAT-darner-v2026.12.10.03.exe-2026-12-10T142424.csv)

Darner v2026.12.13.01: [OCAT-darner-v2026.12.13.01.exe-2026-12-13T165430.csv](https://github.com/user-attachments/files/36293972/OCAT-darner-v2026.12.13.01.exe-2026-12-13T165430.csv)

## Key Observations

- **`v2026.12.08.01` → `v2026.12.10.03`:** Massive turnaround (+252.8% avg FPS, from `4.07` to `14.35 FPS`), cutting GPU time by 74.5% (`168.6 ms` → `43.0 ms`) and frames >100 ms from `85.2%` down to `7.4%`, though texture and shadow flicker remained.
- **`v2026.12.13.01` (`2026-12-13`) — Severe 8 GB VRAM Collapse:**
  - **Visuals:** Texture and shadow flicker has finally stopped, though other visual artifacts remain.
  - **Early stability vs. Minute 5 collapse:** Minutes 1–3 ran cleanly (`13.74` → `14.40` → **`15.43 FPS`**, `40.7–46.6 ms` GPU, **`22.57 FPS`** sustained 1s peak). However, as soon as the RTX 3060 Ti's **8 GB VRAM filled up in Minute 5**, performance **collapsed below 2 FPS** (`1.55 FPS` avg, `631.5 ms` GPU time, 100% frames >100 ms, `84` frames >500 ms across the run, worst spike `2244.9 ms`).
  - **Likely cause:** `.12.02` removed the automatic streaming hard cap on 8 GB GPUs, allowing allocations to spill into system RAM over PCIe. Setting `DARNER_STREAM_HARD_CAP=1` restores the old cap, but out of the box `12.13.01` is unplayable in normal sessions on 8 GB cards.
