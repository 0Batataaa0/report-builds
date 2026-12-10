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

**OCAT logs:**
- 1.6.1: [OCAT-clancy.exe-2026-12-09T145543.csv](https://github.com/user-attachments/files/36130088/OCAT-clancy.exe-2026-12-09T145543.csv)
- 1.6.2: [OCAT-clancy.exe-2026-12-09T155136.csv](https://github.com/user-attachments/files/36117288/OCAT-clancy.exe-2026-12-09T155136.csv)
- 1.6.3: [OCAT-clancy.exe-2026-12-09T204520.csv](https://github.com/user-attachments/files/36129998/OCAT-clancy.exe-2026-12-09T204520.csv)
- 1.6.5: [OCAT-clancy.exe-2026-12-10T082939.csv](https://github.com/user-attachments/files/36160443/OCAT-clancy.exe-2026-12-10T082939.csv)
- 1.7.0: [OCAT-clancy.exe-2026-12-10T113828.csv](https://github.com/user-attachments/files/36169176/OCAT-clancy.exe-2026-12-10T113828.csv)
- 1.7.1: [OCAT-clancy.exe-2026-12-10T125746.csv](https://github.com/user-attachments/files/36173497/OCAT-clancy.exe-2026-12-10T125746.csv)

| Metric | Clancy 1.6.1 | Clancy 1.6.2 | Clancy 1.6.3 | Clancy 1.6.5 | Clancy 1.7.0 | Clancy 1.7.1 | 1.7.1 vs 1.7.0 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Average FPS | 11.67 FPS (85.7 ms) | 13.62 FPS (73.4 ms) | 14.47 FPS (69.1 ms) | 15.03 FPS (66.5 ms) | 14.10 FPS (70.9 ms) | **15.31 FPS (65.3 ms)** | **+8.6%** |
| Median FPS | 12.41 FPS (80.6 ms) | 13.72 FPS (72.9 ms) | 15.63 FPS (64.0 ms) | 16.09 FPS (62.1 ms) | 15.06 FPS (66.4 ms) | **16.25 FPS (61.6 ms)** | **+7.9%** |
| 1% Low / p99 | 4.17 FPS (183.0 ms) | 5.22 FPS (153.6 ms) | 4.19 FPS (175.1 ms) | 3.65 FPS (166.3 ms) | 3.22 FPS (162.2 ms) | **4.88 FPS (148.7 ms)** | **+49.6% / -8.3% ms** |
| 0.1% Low / worst spike | 2.53 FPS (506.5 ms) | 3.26 FPS (314.3 ms) | 2.66 FPS (518.6 ms) | 1.14 FPS (1617.0 ms) | 0.81 FPS (2568.1 ms) | **2.78 FPS (591.7 ms)** | **+196.7%** |
| GPU Time (RenderComplete) | 81.5 ms | 66.2 ms | 50.2 ms | 49.9 ms | 39.5 ms | **37.1 ms** | **-6.1% (-54.5% vs 1.6.1)** |
| Frames > 100 ms (<10 FPS) | 20.2% (651) | 7.3% (178) | 6.8% (298) | 5.7% (257) | 6.7% (285) | **4.0% (185)** | **-2.7 pp (~5.0x fewer vs 1.6.1)** |


1.6.1 - 1.6.3: Flicker in textures and shadows: shadows alternate between rendered and not rendered, and textures alternate between normal and low quality. The artifact appears only during camera movement and is absent when the view is stationary.

1.6.5+ Texture and shadow flickering are completely gone now. Two remaining visual issues are: poor view distance/LOD quality — objects at medium and far distances render at noticeably lower quality compared to the Xbox Series X — and some shadows render at low resolution.
