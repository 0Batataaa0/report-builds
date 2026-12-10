| Metric | Darner v2026.12.08.01 | Darner v2026.12.10.03 | 12.10.03 vs 12.08.01 |
|---|---:|---:|---:|
| Average FPS | 4.07 FPS (246.0 ms) | **14.35 FPS (69.7 ms)** | **+252.8% (~3.5x)** |
| Median FPS | 7.35 FPS (136.1 ms) | **15.85 FPS (63.1 ms)** | **+115.8%** |
| 1% Low / p99 | 0.18 FPS (3997.3 ms) | **3.75 FPS (194.8 ms)** | **+1977.0% / -95.1% ms** |
| 0.1% Low / worst spike | 0.14 FPS (7660.0 ms) | **2.25 FPS (571.7 ms)** | **+1488.5% / -92.5% ms** |
| GPU Time (RenderComplete) | 168.6 ms | **43.0 ms** | **-74.5%** |
| Frames > 100 ms (<10 FPS) | 85.2% (1038) | **7.4% (318)** | **-77.7 pp (~11.5x fewer)** |

Darner v2026.12.08.01: [OCAT-darner-v2026.12.08.01.exe-2026-12-09T152131.csv](https://github.com/user-attachments/files/36179846/OCAT-darner-v2026.12.08.01.exe-2026-12-09T152131.csv)

Darner v2026.12.10.03: [OCAT-darner-v2026.12.10.03.exe-2026-12-10T142424.csv](https://github.com/user-attachments/files/36179806/OCAT-darner-v2026.12.10.03.exe-2026-12-10T142424.csv)

Visual issues include flicker in textures and shadows — shadows alternate between rendered and not rendered, and textures alternate between normal and low quality — which appears only during camera movement and is absent when the view is stationary. In addition, view distance/LOD quality is poor, with objects at medium and far distances rendering at noticeably lower quality compared to the Xbox Series X, and some shadows render at low resolution.
