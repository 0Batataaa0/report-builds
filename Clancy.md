# Clancy (`ka1qux/clancy-larp`) — OCAT Benchmark Report

**Hardware & Profile:** NVIDIA GeForce RTX 3060 Ti (8 GB VRAM) · AMD Ryzen 5 3600 · 32 GB DDR4 2667 MT/s (ASRock B450M Steel Legend, BIOS `10.70`) · Windows 11 Pro 26H2 · NVIDIA Driver `621.47` (`r621_44`)  
**Settings:** `2560x1440` (1440p) · Xbox Series X Profile (**RT ON**) · **DLSS Quality** · 5-minute OCAT captures  
**Current Score (0–120):** **75 / 120** (`1.8.3`, OCAT confirmed on `2026-12-13`) — Performance `20/35` · Memory `19/25` · Stability `19/20` · Visuals `17/20` · Bonus `0/20`

---

## Generation Comparison: `1.6` vs `1.7` vs `1.8.3`

Comparing the strongest build of each branch (`1.6.5` for 1.6, `1.7.1` & `1.7.2` for 1.7, and `1.8.3` for 1.8):

| Metric | Best `1.6` (`1.6.5`) | Best `1.7` (`1.7.1` / `1.7.2`) | **`1.8.3`** *(Pipeline Wait Off)* | Delta (`1.8.3` vs `1.6.5`) | Delta (`1.8.3` vs `1.7.1`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Avg FPS** | 15.03 (66.5 ms) | 15.31 (65.3 ms) / 15.09 | **15.64 (63.9 ms)** | **+4.1%** | **+2.2%** |
| **Median FPS** | 16.09 | 16.25 / 15.78 | **16.49** | **+2.5%** | **+1.5%** |
| **1% Low FPS** | 3.68 | 4.88 / **5.22** | 5.11 *(5.20 Ind. Flip)* | **+38.9%** | **+4.7%** |
| **p99 Frametime** | 166.3 ms | 148.7 ms / 144.9 ms | **124.3 ms** | **-25.3%** | **-16.4%** |
| **0.1% Low FPS** | 1.30 | 2.78 / **3.30** | 1.95 | **+50.0%** | -29.9% |
| **Worst Spike** | 1617.0 ms | 591.7 ms / **403.9 ms** | 596.9 ms *(3 >500 ms)* | **-63.1%** | +0.9% |
| **Frames >100 ms** | 5.7% (257) | 4.0% (185) / 5.2% (229) | **3.4% (162)** | **-40.4%** | **-15.0%** |
| **Frames >200 ms** | 30 | 17 / **12** | **12** | **-60.0%** | **-29.4%** |
| **GPU RenderComplete** | 49.9 ms | **37.1 ms** / 43.5 ms | 45.2 ms *(med 39.4 ms)* | **-9.4%** | +21.8% |
| **Visuals (NVIDIA)** | Flicker fixed | No flicker | No flicker + long-session view retention | — | — |

---

## Full Version History (`1.6.1` → `1.8.3`)

*Single best 5-minute run per version. All runs captured at `2560x1440`, Series X RT ON, DLSS Quality.*

| Version | Date | Frames | Avg FPS (ms) | Med FPS | 1% Low (p99) | 0.1% Low (Worst) | GPU RenderComplete | >100 ms | >200 ms | >500 ms | OCAT Log |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.6.1** | 2026-12-09 | 3,225 | 11.67 (85.7) | 12.41 | 4.20 (183.0 ms) | 2.67 (506.5 ms) | 81.5 ms | 20.2% (651) | 22 | 1 | [OCAT-clancy.exe-2026-12-09T145543.csv](https://github.com/user-attachments/files/36130088/OCAT-clancy.exe-2026-12-09T145543.csv) |
| **1.6.2** | 2026-12-09 | 2,430 | 13.62 (73.4) | 13.72 | 5.26 (153.6 ms) | 3.45 (314.3 ms) | 66.2 ms | 7.3% (178) | 5 | 0 | [OCAT-clancy.exe-2026-12-09T155136.csv](https://github.com/user-attachments/files/36117288/OCAT-clancy.exe-2026-12-09T155136.csv) |
| **1.6.3** | 2026-12-09 | 4,353 | 14.47 (69.1) | 15.63 | 4.22 (175.1 ms) | 2.77 (518.6 ms) | 50.2 ms | 6.8% (298) | 32 | 1 | [OCAT-clancy.exe-2026-12-09T204520.csv](https://github.com/user-attachments/files/36129998/OCAT-clancy.exe-2026-12-09T204520.csv) |
| **1.6.5** | 2026-12-10 | 4,522 | 15.03 (66.5) | 16.09 | 3.68 (166.3 ms) | 1.30 (1617.0 ms) | 49.9 ms | 5.7% (257) | 30 | 2 | [OCAT-clancy.exe-2026-12-10T082939.csv](https://github.com/user-attachments/files/36160443/OCAT-clancy.exe-2026-12-10T082939.csv) |
| **1.7.0** | 2026-12-10 | 4,237 | 14.10 (70.9) | 15.06 | 3.26 (162.2 ms) | 0.94 (2568.1 ms) | 39.5 ms | 6.7% (285) | 16 | 3 | [OCAT-clancy.exe-2026-12-10T113828.csv](https://github.com/user-attachments/files/36169176/OCAT-clancy.exe-2026-12-10T113828.csv) |
| **1.7.1** | 2026-12-10 | 4,576 | 15.31 (65.3) | 16.25 | 4.88 (148.7 ms) | 2.78 (591.7 ms) | **37.1 ms** | 4.0% (185) | 17 | 1 | [OCAT-clancy.exe-2026-12-10T125746.csv](https://github.com/user-attachments/files/36173497/OCAT-clancy.exe-2026-12-10T125746.csv) |
| **1.7.2** *(Run #2)* | 2026-12-10 | 4,434 | 15.09 (66.3) | 15.78 | **5.22** (144.9 ms) | **3.30** (403.9 ms) | 43.5 ms | 5.2% (229) | **12** | **0** | [OCAT-clancy.exe-2026-12-10T165347.csv](https://github.com/user-attachments/files/36182641/OCAT-clancy.exe-2026-12-10T165347.csv) |
| **1.7.6** | 2026-12-11 | 3,896 | 12.98 (77.0) | 13.39 | 4.69 (170.4 ms) | 3.21 (**380.9 ms**) | 67.7 ms | 15.3% (595) | 19 | **0** | [OCAT-clancy.exe-2026-12-11T185324.csv](https://github.com/user-attachments/files/36244775/OCAT-clancy.exe-2026-12-11T185324.csv)|
| **1.8.3** | 2026-12-13 | 4,702 | **15.64 (63.9)** | **16.49** | 5.11 (**124.3 ms**) | 1.95 (596.9 ms) | 45.2 ms | **3.4% (162)** | **12** | 3 | [OCAT-clancy.exe-2026-12-13T113528.csv](https://github.com/user-attachments/files/36290930/OCAT-clancy.exe-2026-12-13T113528.csv) |

---

## Key Observations by Generation

- **`1.6.x` (`1.6.1` → `1.6.5`):** Huge initial jump from `11.67` to `15.03 FPS` (+28.8%), cutting GPU time from `81.5 ms` down to `49.9 ms`. `1.6.5` eliminated texture/shadow flicker on NVIDIA, though severe >1s hitch spikes still occurred (`1617.0 ms`).
- **`1.7.x` (`1.7.0` → `1.7.6`):** `1.7.1` set the lowest average GPU time (`37.1 ms`) and hit `15.31 FPS`, while `1.7.2` (Run #2) delivered the cleanest worst-case tail (`0` spikes >500 ms, `3.30 FPS` 0.1% low). `1.7.6` regressed mid-run (GPU jumped from `41 ms` to `~90 ms` in Minutes 3–5) despite keeping the lowest single worst spike (`380.9 ms`).
- **`1.8.3` (`2026-12-13`, Pipeline Wait per Frame: Off):** New overall records in **Avg FPS (`15.64`)**, **p99 (`124.3 ms`)**, and **frames >100 ms (`3.4% / 162`)**, tying the **Median FPS (`16.49`)** record. Sustained peak reached **26.91 FPS** (best 1s window) / **26.12 FPS** (3s). Resolved `1.7.6`'s permanent VRAM/GPU wall: opened Minute 1 at **18.23 FPS** (`33.5 ms` GPU), dipped temporarily in Minute 4 (`13.09 FPS` / `64.4 ms`), and fully recovered in Minute 5 to **16.23 FPS** (`41.5 ms`).

1.6.1 - 1.6.3: Flicker in textures and shadows: shadows alternate between rendered and not rendered, and textures alternate between normal and low quality. The artifact appears only during camera movement and is absent when the view is stationary.

1.6.5+ Texture and shadow flickering are completely gone now. Two remaining visual issues are: poor view distance/LOD quality — objects at medium and far distances render at noticeably lower quality compared to the Xbox Series X — and some shadows render at low resolution.


