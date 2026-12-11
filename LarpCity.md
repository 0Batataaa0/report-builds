| Metric | LarpCity v1.3.0 | LarpCity v1.3.1-rc.3 (Run #1) | LarpCity v1.3.1-rc.3 (Run #2) | LarpCity v1.3.1 | 1.3.1 vs rc.3 (Run #2) |
|:---|:---:|:---:|:---:|:---:|:---:|
| Average FPS | 14.23 FPS (70.3 ms) | 13.74 FPS (72.8 ms) | 14.85 FPS (67.4 ms) | **15.31 FPS (65.3 ms)** | **+3.1% (+7.6% vs 1.3.0)** |
| Median FPS | 15.79 FPS (63.3 ms) | 15.79 FPS (63.3 ms) | 16.35 FPS (61.1 ms) | **16.49 FPS (60.6 ms)** | **+0.9%** |
| 1% Low / p99 | 3.51 FPS (200.1 ms) | 2.51 FPS (231.3 ms) | 3.43 FPS (206.2 ms) | **4.03 FPS (168.3 ms)** | **+17.5% / -18.4% ms** |
| 0.1% Low / worst spike | 1.54 FPS (1529.1 ms) | 0.78 FPS (2109.4 ms) | **2.13 FPS (563.6 ms)** | 1.94 FPS (614.3 ms) | -8.9% / +9.0% ms |
| GPU Time (RenderComplete) | 40.9 ms | 42.7 ms | 39.3 ms | **39.1 ms** | **-0.5% (-4.4% vs 1.3.0)** |
| Frames > 100 ms (<10 FPS) | 9.2% (373) | 9.8% (367) | 8.5% (377) | **5.7% (262)** | **-2.8 pp (~1.6x fewer vs 1.3.0)** |

LarpCity v1.3.0: [OCAT-larp.exe-2026-12-09T183955.csv](https://github.com/user-attachments/files/36179769/OCAT-larp.exe-2026-12-09T183955.csv)

LarpCity v1.3.1-rc.3 (Run #1): [OCAT-larp.exe-2026-12-09T201044.csv](https://github.com/user-attachments/files/36179773/OCAT-larp.exe-2026-12-09T201044.csv)

LarpCity v1.3.1-rc.3 (Run #2): [OCAT-larp.exe-2026-12-09T202323.csv](https://github.com/user-attachments/files/36179779/OCAT-larp.exe-2026-12-09T202323.csv)

LarpCity v1.3.1: [OCAT-larp.exe-2026-12-11T181953.csv](https://github.com/user-attachments/files/36243412/OCAT-larp.exe-2026-12-11T181953.csv)

Visual issues include flicker in textures and shadows – shadows alternate between rendered and not rendered, and textures alternate between normal and low quality – which appears only during camera movement and is absent when the view is stationary. In addition, view distance/LOD quality is poor, with objects at medium and far distances rendering at noticeably lower quality compared to the Xbox Series X, and some shadows render at low resolution.
