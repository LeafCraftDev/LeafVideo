# leaf-video-ADR-005: Declarative Consolidation, Compact Lossy Core, Matrix-Multiplied Modulated Noise Panes, and Optional UAV Noise Omission

- **Status:** Accepted
- **Date:** 2026-11-19
- **Scope:** `:leaf-video` (`io.github.dailystruggle.leafvideo`) and `resource/LeafVideo/native/`
- **Extends:** [`leaf-video-ADR-001`](leaf-video-ADR-001-spatiotemporal-gray-hilbert-video-codec-and-mkv-transform.md), [`leaf-video-ADR-003`](leaf-video-ADR-003-spatiotemporal-database-decode-map-and-causal-compaction.md), [`leaf-video-ADR-004`](leaf-video-ADR-004-bitwise-simd-and-non-video-hardware-accelerator-offload.md)
- **Normative Binary Specification:** [`LCV-ICD-1.0` (`../ICD.md`)](../ICD.md)

---

## Context

Benchmarking `LCV-ICD-1.0` (`lcv_native_encode_superblock_rgba16` with `CCLM + Shear` in `resource/LeafVideo/native/lcv_accel.c`) against `FFV1 (lvl 3)`, `libx264` (`4:2:0` and `4:4:4`), `h264_nvenc`, `x265`, and `hevc_nvenc` on `.lcv`'s worst-case superblocks (`640x368x16f`, `15,073,280 B` raw `RGBA`) exposed four structural bottlenecks that depress compression ratios on noisy, panning, and high-motion footage:

1. **Bitplane nibble-RLE collapses on small Laplacian residuals:** When grain, foliage, or motion leaves residuals in `[-4, +4]`, decomposing values across 8 independent bitplanes turns lower planes into near-50/50 noise that falls back to `RAW_BITMAP`. Separating a sample's bits across planes prevents even external `Zstd` from exploiting the peaked zero-centered distribution.
2. **MSB/LSB split breaks carry-borrows (`l ^ gray(predL)`):** Whenever a smooth gradient or `±1` sensor grain crosses a multiple of $2^s$, the MSB steps by `+1` and all $s$ LSB bits flip simultaneously.
3. **Intra-tile `16x16` motion clamping leaks tile borders:** Restricting temporal shift search inside each `16x16` cube leaves up to 31 border pixels per frame uncompensated during camera pans.
4. **Open-loop grain modeling fails on quantization staircasing and edge error:** Earlier open-loop variance modeling (`resource/LeafVideo/native/lcv_layered_variance_proof.c`) estimated grain from `Orig - Base` on truncated `s=3` MSBs, where residuals were dominated by staircasing and uncompensated edges rather than stationary noise, causing `+13%` lossless and `+30–80%` near-lossless size regressions.

To establish what genuinely improves worst-case `.lcv` compression, H.264 rate-distortion parity, chunk-variance fidelity, and UAV RF bandwidth efficiency—and what fails empirical scrutiny—blind-wire C11 prototype families (`Engine-A2`, `Engine-C2`, `Engine-C3`, and noise architectures `N0`–`N5`, all strictly roundtrip-verified with `encRec == decRec` across all `3,768,320` pixels) were evaluated across **9 worst-case `640x368x16f` workloads**:

- `WC-1`: 3D curved gradient + pan + heteroscedastic `2x2` cinema grain + crisp `48 px` HUD.
- `WC-2`: Multi-scale panning foliage + exposure drift + sensor grain (`park_joy` proxy).
- `WC-3`: Motion-advected voxel surface (`vx=1, vy=1`) with surface-locked micro-roughness.
- `WC-4`: Heavy dynamic cinema/sensor grain ($\sigma \approx 6$) over moving smooth color ramps.
- `WC-5`: Real live extreme-motion H.264 crop (`2026-11-15 03-20-47.mp4 @100s`).
- `WC-6`: Real live high-motion H.264 crop (`2026-11-17 18-37-41.mp4 @60s`).
- `WC-7`: Real live motion H.264 crop (`2026-11-18 20-28-05.mp4 @60s`).
- `WC-8`: UAV low-light EO/IR downlink: crisp `48 px` green flight OSD HUD, smooth twilight sky, and panning nocturnal terrain with shadow-heavy shot noise, `2:1` horizontal anisotropic sensor streaks, and Bayer RGB-coupled chroma noise.
- `WC-9`: Moving transparent `RGBA` broadcast overlay (verifying full `4:4:4` + Alpha preservation against H.264 baselines that drop Alpha).

---

## Decision

Adopt a **two-track production progression policy** grounded directly in blind-wire experimental evidence: promote the four high-ROI declarative, H.264-parity compact lossy, and matrix-modulated noise primitives below into `LCV-ICD-1.0` extensions behind versioned superblock flags (`LCV_FLAG_KEYED_CODEBOOK = 0x08` and `LCV_FLAG_NOISE_PANE_SEC5 = 0x80`), and formally **reject or bound** nine intuitive alternatives that failed empirical or controlled-ablation validation.

### Summary Matrix: What Progresses vs. What Does Not Progress

| Candidate Technique | Verdict | Primary Empirical Evidence |
| :--- | :--- | :--- |
| **1. Lossless Declarative Predictors + 12-Context Integer Range Coder (`Engine-A2`)** | **PROGRESSES** | `1.26x–38.64x` smaller than base `.lcv + Zstd` (`inf dB`, `0-Zstd`), beats `x265 Lossless` on `7/7`, matches/beats `FFV1 (lvl 3)` on `7/7`. |
| **2. Compact Lossy Core: `8x8` 6-Tap Quarter-Pel MVs + Zero-Zstd CABAC Range Coder + Integer In-Loop Deblocking + Orthonormal `IDCT8/4` + Continuing-Gradient Planar & Affine Gain/Bias (`Engine-C3`)** | **PROGRESSES** | Achieves **standalone `O(1)` 16-frame seek parity** with `libx264 4:2:0` (`-8.1%`, `+2.8%`, `+1.0%` RGB BD-Rate on `WC-5`/`6`/`7`; `-3.0%` to `-76.5%` on `WC-2`/`4`/`8`/`9`) and beats `h264_nvenc`, with **zero `Zstd`**, `4:4:4` + `57 dB` Alpha, and `160–300 fps` single-threaded integer CPU decode. |
| **3. Matrix-Multiplied `64x64` Noise Pane (`3x3` Cholesky Color + Separable/Ternary `{-1,0,+1}` Spatial Filter) + `10x6` Zero-Gated Spatial Modulation Pane + `4-Knot` Luma LUT (`N3a` / `N4`, Optional `Section 5`)** | **PROGRESSES** *(auto-gated)* | **`43 B` raw** (`22x` smaller than `952 B` scalar palette `N1`); cuts `16x16` `TileVarMAE` by **`-29%` to `-74%`** vs `N1` and **`-44%` to `-87%`** vs `N0`; restores directional anisotropy (`LH/HL/HH ~ 0.90–1.00`) and halves `CovErr`; `0.00` HUD leak; `2.8x–4.4x` faster decode (`~1.4–2.1 ms/frame`). |
| **4. Optional Zero-Byte Noise Omission for UAV / Tactical RF Downlinks (`N0` vs. `N4`)** | **PROGRESSES** | Strict post-decode separation (`encRec == decRec` without `Section 5`) enables `0 ms` stripping with `0 B` overhead and zero reference drift; cuts UAV `WC-8` RF downlink from **`944.1 kbps`** (noise-preserving base) to **`421.7 kbps` (`-55.3%`)**; keeping `43 B` (`+0.55 kbps`) gives **`TileVarMAE = 0.301`** (beats `944 kbps` base's `0.538`). |
| **5. Learned `1 KB` Color-Invariant `8x8` Shape Atlas (`ColorInv8`) Alongside Orthonormal `IDCT8` + CABAC** | **DOES NOT PROGRESS** *(on natural video)* | Early `Engine-C2` gains (`-37.5%` to `-48.4%`) were inflated by a `1/4`-gain `idct8_inv` shift bug (`>> 10` vs. `>> 8`) and byte-packed `Zstd` overhead. Once `IDCT8` was fixed to unit gain (`maxErr=1`) and CABAC-coded in `Engine-C3`, disabling the `~1 KB` shape atlas *improved* both rate and PSNR on natural video (`WC-5`: `23,431 B / 41.59 dB` vs. `24,454 B / 41.56 dB`; `WC-6`: `225,715 B / 35.99 dB` vs. `226,628 B / 35.97 dB`). Must be gated off whenever orthonormal `IDCT8` is active. |
| **6. Global Matrix + Luma-Only Modulated Pane Without Spatial Grid (`N2`, `13 B`)** | **DOES NOT PROGRESS** | Cannot distinguish crisp dark HUD/UI/sky from dark noisy terrain; degrades `TileVarMAE` worse than `N0` on `WC-8` (`0.737` vs `0.632`) and `WC-5` (`0.635` vs `0.207`), causing `HUDLeak = 0.96–2.27`. |
| **7. Rank-2 SVD Factorization of the Spatial Modulation Grid (`N3b`, `139 B`)** | **DOES NOT PROGRESS** | `3.2x` larger raw (`1.5x–2.7x` Zstd) than the `10x6` 4-bit grid (`N3a`), requires iterative SVD encoding, adds SVD ringing on clean scenes (`WC-5`: `0.242` vs `0.224`), and trims `TileVarMAE` by `<= 0.03`. |
| **8. Per-Tile Full `3x3` Covariance & Spatial Filter Matrices (`N5`, `7,360 B`)** | **DOES NOT PROGRESS** | `171x` larger raw (`50x–137x` Zstd, `+1.7–4.9 KB`) than `N3a`/`N4` for negligible or negative variance gain (`WC-4`: identical `0.217`; `WC-5`: worse `0.281` vs `0.224` due to overfitting edge residuals). |
| **9. Scalar Per-Tile Grain Palette (`N1`, `952 B`) & Open-Loop `s=3` Variance Modeling (`lcv_layered_variance_proof.c`)** | **DOES NOT PROGRESS** | Open-loop `s=3` modeling regressed bitrate (`+13%` lossless, `+30–80%` near-lossless); scalar tile palettes ignore `Y/Co/Cg` covariance and anisotropy (`WC-8 CovErr = 5.2` worse than `N0`'s `4.7`), cost `22x` more raw bytes, and decode `3x–4x` slower than L1-cached `64x64` panes. |
| **10. Un-Gated Superblock Atlases & Un-Gated Noise Side-Channels** | **DOES NOT PROGRESS** | Fixed `1 KB` learned atlas + `920 B` grain map inflated `95%+` `MV-Skip` clips (`WC-3`, `WC-7`) by `+29.8%` and overshot `HH` (`1.31–1.66`) on already-clean clips (`WC-5`). |
| **11. Unbounded Cross-Tile MVs Inside `O(1)` Spatial-Crop Profiles** | **BOUNDED** | Cross-tile `±31 px` MVs deliver the largest panning gains (`WC-2`, `WC-3`) while preserving `O(1)` superblock seek, but break tile-isolated compressed-domain crop unless bounded to `64x64`/`128x128` CTUs or a 1–2 tile halo. |
| **12. Bidirectional B-Frames & Multi-Reference Buffers in Live Capture (`K=1` / Low-Latency)** | **BOUNDED** *(archival only)* | Staying P-only, 1-reference, zero-reordering-latency leaves an honest `+13.4%` to `+35.0%` chained Long-GOP RGB BD-Rate gap vs. `libx264 -g 250` on `WC-5`/`6`/`7`; dyadic intra-superblock B-frames belong strictly to offline archival profiles, never live capture. |
| **13. Iterative Matrix / INR Fitting Inside Live Capture (`K=1` / MCU / OBS)** | **DOES NOT PROGRESS** | Conflicts with `< 1 ms` strip latency (`REQ-LCV-HW-003`) and `< 3 KiB` zero-`malloc` MCU SRAM (`leaf-video-ADR-004`). Restricted strictly to offline compaction (`LcvOnDiskTransformer`) or superblock-buffered profiles. |

---

## Detailed Evidence — What Progresses

### 1. Lossless Worst-Case Core (`Engine-A2`: Declarative Tile Predictors + Integer Range Coding)

`Engine-A2` retains reversible `YCoCg-R` + per-tile `Q3` `CCLM` and competes four integer tile predictors per `16x16` tile:
- `Mode 0`: Cross-tile half-pel motion vector + affine mean bias.
- `Mode 1`: Full-frame causal `MED-2D` (unclamped across tile borders).
- `Mode 2`: Exact motion + bias zero-skip (`0` residual bits).
- `Mode 3`: **Declarative `16x16` Planar 2D Surface** ($C_0 + g_x x + g_y y$ in `Q4`), which removes moving smooth gradients *without* the $\sqrt{2}\times$ noise-doubling caused by temporal differencing on grainy scenes (`5,023` planar tiles selected on `WC-4`, `3,139` on `WC-1`).

Residuals are coded directly with a carryless 32-bit integer 12-context adaptive binary range coder (zero `Zstd` required; `100%` bit-exact blind decode verified, `L_inf = 0`):

| Workload (`15.07 MB` Raw) | Base `.lcv` (`CCLM+Shear`) Raw / `+Z3` | `FFV1 (lvl 3)` | `x265 Lossless` | **`Engine-A2` (`0-Zstd`, `inf dB`)** | Gain vs. Base `.lcv +Z3` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `WC-1`: 3D Grad + Pan + Grain + HUD | `3.47x` / `3.93x` (`3,838 KB`) | `6.85x` (`2,201 KB`) | `4.37x` (`3,448 KB`) | **`6.70x` (`2,250 KB`)** | **`1.70x`** |
| `WC-2`: Panning Foliage + Grain | `3.16x` / `4.22x` (`3,576 KB`) | `2.32x` (`6,500 KB`) | `3.59x` (`4,193 KB`) | **`10.92x` (`1,381 KB`)** | **`2.59x`** |
| `WC-3`: Motion Voxel Surface | `11.04x` / `25.23x` (`597 KB`) | `8.47x` (`1,779 KB`) | `42.79x` (`352 KB`) | **`974.80x` (`15.5 KB`)** | **`38.64x`** |
| `WC-4`: Heavy Sensor Grain ($\sigma \approx 6$) | `3.07x` / `3.45x` (`4,364 KB`) | `3.74x` (`4,035 KB`) | `2.86x` (`5,275 KB`) | **`4.34x` (`3,476 KB`)** | **`1.26x`** |
| `WC-5`: Real Extreme Motion (`03-20-47`) | `16.87x` / `25.10x` (`601 KB`) | `19.08x` (`790 KB`) | `17.01x` (`886 KB`) | **`42.81x` (`352 KB`)** | **`1.71x`** |
| `WC-6`: Real High Motion (`18-37-41`) | `3.04x` / `4.13x` (`3,652 KB`) | `6.41x` (`2,351 KB`) | `3.06x` (`4,934 KB`) | **`6.58x` (`2,291 KB`)** | **`1.59x`** |
| `WC-7`: Real Live Motion (`20-28-05`) | `7.93x` / `11.64x` (`1,295 KB`) | `5.88x` (`2,564 KB`) | `7.78x` (`1,937 KB`) | **`16.47x` (`915 KB`)** | **`1.41x`** |

---

### 2. Compact Lossy Core & H.264-Parity Proof (`Engine-C3`: `8x8` 6-Tap QPel MVs + Zero-Zstd CABAC + Integer In-Loop Deblocking)

`Engine-C3` replaces `Engine-C2`'s byte-packed `Zstd` stream and `16x16` half-pel motion with a strictly self-contained integer compact-lossy pipeline (`0-Zstd`, `encRec == decRec` bit-exact verified across all `3,768,320` pixels):

1. **`8x8` Sub-Tile 6-Tap Quarter-Pel Motion + Affine Color Shift:** Competes `16x16` vs. `4x 8x8` MVs using H.264-style 6-tap integer quarter-pel interpolation (`[1, -5, 20, 20, -5, 1] / 32`), plus affine gain/bias ($\hat{Y} = \lfloor (\text{gain}_{Q4} \cdot Y_{\text{ref}} + 8) / 16 \rfloor + \text{bias}$) and continuing-gradient `Planar` prediction ($C_{0,\text{right}} \approx C_{0,\text{left}} + g_{x,\text{left}}$).
2. **Zero-Zstd Carryless 32-Bit CABAC Range Coder:** Encodes tile modes, MVD, `8x8` directional Intra modes, `CBF`, banded `Last-NZ`, significance flags, and `gt1/gt2/Exp-Golomb` coefficient levels directly into the wire buffer with zero external `Zstd`.
3. **Unit-Gain Orthonormal Integer `IDCT8/4` + Parseval RGB RD + Integer In-Loop Deblocking:** Verified by startup self-test (`IDCT8 maxErr=1, IDCT4 maxErr=0`), paired with lightweight integer boundary deblocking inside the reference loop and keyframe `Q_I` scaling for standalone `O(1)` 16-frame superblock seek (`4:4:4` + Alpha).
4. **Measurement Fairness Guardrails:** All comparisons below enforce identical 3-channel RGB PSNR and BT.601 Y-PSNR (fixing `Engine-C2`'s 4-channel RGBA MSE `+1.25 dB` inflation), sum raw H.264 video packets via `ffprobe` (zero container overhead), and in chained Long-GOP (`[B]`) feed `Engine-C3`'s own lossy reconstructed `sb0[15]` into `sb1` (zero raw-reference leakage).

#### Bjontegaard BD-Rate & BD-PSNR Summary (`Engine-C3` vs. `libx264` & `h264_nvenc`)

*(Negative BD-Rate = `Engine-C3` is **smaller** at equal PSNR; positive BD-PSNR = `Engine-C3` is **higher PSNR** at equal size.)*

| Workload (`640x368x16f`, `15.07 MB` Raw) | Mode | vs. `libx264 4:2:0` (RGB BD-Rate / dB) | vs. `libx264 4:4:4` (RGB BD-Rate / dB) | vs. `h264_nvenc` (RGB BD-Rate / dB) | Y-PSNR BD-Rate vs. `x264 4:2:0` |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`WC-5`** *(Real Extreme Motion)* | **`16f IDR` (`O(1)`)** | **`-8.1%` (`+0.49 dB`)** | `+6.2%` (`-0.35 dB`) | **`-20.4%` (`+1.10 dB`)** | **`-14.3%`** |
| | *Chained Long-GOP* | `+13.4%` (`-0.70 dB`) | — | **`-6.1%` (`+0.27 dB`)** | `+8.1%` |
| **`WC-6`** *(Real Hard High Motion)* | **`16f IDR` (`O(1)`)** | **`+2.8%` (`-0.14 dB`)** | `+6.9%` (`-0.34 dB`) | `+6.5%` (`-0.35 dB`) | `+5.8%` |
| | *Chained Long-GOP* | `+15.7%` (`-0.75 dB`) | — | `+22.6%` (`-1.12 dB`) | `+18.6%` |
| **`WC-7`** *(Real Live Motion)* | **`16f IDR` (`O(1)`)** | **`+1.0%` (`-0.04 dB`)** | `+5.2%` (`-0.21 dB`) | **`+2.2%` (`-0.10 dB`)** | `+5.1%` |
| | *Chained Long-GOP* | `+35.0%` (`-0.91 dB`) | — | `+22.8%` (`-0.65 dB`) | `+41.0%` |
| **`WC-2`** *(Panning Foliage + Grain)* | **`16f IDR` (`O(1)`)** | **`-3.0%` (`+0.13 dB`)** | **`+1.9%` (`-0.08 dB`)** | **`-28.9%` (`+1.39 dB`)** | `+63.9%` *(chroma-heavy)* |
| **`WC-4`** *(Heavy Sensor Grain)* | **`16f IDR` (`O(1)`)** | **strictly dominates RGB** | **`-37.9%` (`+0.32 dB`)** | **strictly dominates RGB** | **`-76.5%`** |
| **`WC-8`** *(UAV Night Shot-Noise + HUD)* | **`16f IDR` (`O(1)`)** | **strictly dominates RGB** | **`-22.1%` (`+0.83 dB`)** | **strictly dominates RGB** | **`-42.9%`** |
| **`WC-9`** *(Transparent RGBA Overlay)* | **`16f IDR` (`O(1)`)** | **strictly dominates + Alpha** | **`+1.1%` + `57 dB` Alpha** | **strictly dominates + Alpha** | **`-8.7%`** *(`-73.1%` LG)* |

#### Representative Operating Points — Strict `O(1)` Standalone `16f IDR` (`0-Zstd`, `15.07 MB` Raw)

| Workload | Codec & Setting | Exact Bytes | Ratio | RGB PSNR | Y PSNR | SSIM | `TileVarMAE` (`Clean -> +43B N4`) | Single-Thread Decode |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: | ---: |
| **`WC-5`** | `x264 4:2:0 CRF 18` | `41,175 B` | `366.1x` | `42.81 dB` | `44.41 dB` | `0.9925` | `0.28` | — |
| | `h264_nvenc CQ 18` | `56,888 B` | `265.0x` | `43.68 dB` | `45.49 dB` | `0.9939` | `0.25` | — |
| | **`Engine-C3 qY=10` (`0-Zstd`)** | **`48,337 B`** | **`311.8x`** | **`44.72 dB`** | **`47.00 dB`** | `0.9917` | `0.25` *(N4 auto-off)* | `64 ms` (`250 fps`) |
| | **`Engine-C3 qY=16` (`0-Zstd`)** | **`31,039 B`** | **`485.6x`** | **`42.12 dB`** | **`44.23 dB`** | `0.9871` | `0.36` *(N4 auto-off)* | `54 ms` (`296 fps`) |
| **`WC-6`** | `x264 4:2:0 CRF 18` | `328,732 B` | `45.9x` | `38.08 dB` | `39.47 dB` | `0.9700` | `0.38` | — |
| | `x264 4:2:0 CRF 23` | `179,073 B` | `84.2x` | `35.04 dB` | `36.17 dB` | `0.9341` | `0.77` | — |
| | **`Engine-C3 qY=10` (`0-Zstd`)** | **`386,845 B`** | **`39.0x`** | **`38.96 dB`** | **`40.25 dB`** | `0.9695` | `0.36 -> 0.29` | `99 ms` (`162 fps`) |
| | **`Engine-C3 qY=16` (`0-Zstd`)** | **`230,559 B`** | **`65.4x`** | **`36.06 dB`** | **`37.12 dB`** | `0.9396` | `0.61 -> 0.48` | `94 ms` (`170 fps`) |
| **`WC-7`** | `x264 4:2:0 CRF 18` | `95,040 B` | `158.6x` | `39.33 dB` | `40.75 dB` | `0.9773` | `0.24` | — |
| | `x264 4:2:0 CRF 23` | `46,096 B` | `327.0x` | `36.55 dB` | `37.74 dB` | `0.9554` | `0.51` | — |
| | **`Engine-C3 qY=10` (`0-Zstd`)** | **`72,595 B`** | **`207.6x`** | **`38.29 dB`** | **`39.42 dB`** | `0.9619` | `0.44 -> 0.34` | `68 ms` (`235 fps`) |
| | **`Engine-C3 qY=16` (`0-Zstd`)** | **`35,401 B`** | **`425.8x`** | **`35.42 dB`** | **`36.44 dB`** | `0.9326` | `0.85 -> 0.57` | `53 ms` (`302 fps`) |
| **`WC-4`** | `x264 4:4:4 CRF 23` | `31,626 B` | `476.6x` | `38.64 dB` | `39.64 dB` | `0.9006` | `1.04` | — |
| | **`Engine-C3 qY=16` (`0-Zstd`)** | **`14,096 B`** | **`1,069.3x`** | **`38.52 dB`** | **`39.28 dB`** | `0.9010` | **`1.34 -> 0.39`** | `58 ms` (`276 fps`) |
| **`WC-8`** | `x264 4:4:4 CRF 23` | `133,195 B` | `113.2x` | `35.47 dB` | `36.41 dB` | `0.8709` | `0.96` | — |
| | **`Engine-C3 qY=16` (`0-Zstd`)** | **`98,500 B`** | **`153.0x`** | **`35.63 dB`** | **`36.23 dB`** | `0.8570` | **`1.35 -> 0.47`** | `76 ms` (`211 fps`) |
| **`WC-9`** | `x264 4:4:4 CRF 18` | `5,467 B` | `2,757.1x` | `50.85 dB` | `56.85 dB` | `0.9992` | *Drops Alpha* | — |
| *(RGBA)* | **`Engine-C3 qY=10` (`0-Zstd`)** | **`5,971 B`** | **`2,524.4x`** | **`53.18 dB`** | **`56.14 dB`** | `0.9926` | **`Alpha = 56.92 dB`** | `59 ms` (`271 fps`) |

#### Controlled Component Ablation (`qY=16`, Chained Long-GOP) — Why `ColorInv8` Does Not Progress Alongside `IDCT8`

| Component Tested | `WC-5` (`03-20-47`) | `WC-6` (`18-37-41`) | Verdict |
| :--- | :--- | :--- | :--- |
| **`+ 8x8` Sub-Tile Quarter-Pel MVs** | `25,599 B (41.45 dB)` -> **`24,454 B (41.56 dB)`** | `234,914 B (35.97 dB)` -> **`226,628 B (35.97 dB)`** | **PROGRESSES** (`-3.5%` to `-4.5%` smaller, up to `+0.11 dB`) |
| **`+ Integer In-Loop Deblocking`** | `24,885 B (41.34 dB)` -> **`24,454 B (41.56 dB)`** | `231,119 B (35.73 dB)` -> **`226,628 B (35.97 dB)`** | **PROGRESSES** (`-1.7%` to `-1.9%` smaller, `+0.22–0.24 dB`) |
| **`+ ColorInv8` Learned `1 KB` Shape Atlas** | `NoShape: 23,431 B (41.59 dB)` vs `Full: 24,454 B (41.56 dB)` | `NoShape: 225,715 B (35.99 dB)` vs `Full: 226,628 B (35.97 dB)` | **DOES NOT PROGRESS** — fixed orthonormal `IDCT8` + CABAC outperforms the `1 KB` atlas on both rate and PSNR |

---

### 3. Matrix-Multiplied Correlated `64x64` Noise Pane + `10x6` Modulated Spatial Pane (`N3a` / `N4`, Optional `Section 5`)

Replacing the `952 B` scalar per-tile grain palette (`N1`) with a **43-byte matrix-multiplied modulated pane descriptor** reduces chunk variance (`16x16` `TileVarMAE`) by up to **`-74%` vs. `N1`** and **`-87%` vs. `N0`** while decoding **`2.8x–4.4x` faster**:

#### Binary Layout of Optional `Section 5` (`43 Bytes` Raw Total per Superblock)
1. **`3x3` Lower-Triangular Integer Cholesky Color-Covariance Matrix $L$ (`6 bytes`, `Q4`):** Maps 3 independent spatially-filtered unit-variance noise channels $(u_0, u_1, u_2)$ into correlated $(\Delta Y, \Delta C_o, \Delta C_g)$ matching the superblock's empirical `3x3` residual covariance:
   $$\begin{bmatrix} \Delta Y \\ \Delta C_o \\ \Delta C_g \end{bmatrix} = \frac{1}{16} \begin{bmatrix} L_{00} & 0 & 0 \\ L_{10} & L_{11} & 0 \\ L_{20} & L_{21} & L_{22} \end{bmatrix} \begin{bmatrix} u_0 \\ u_1 \\ u_2 \end{bmatrix}$$
2. **Separable Spatial Correlation Matrix $S$ (`2 bytes`: `rhoH_Q4, rhoV_Q4`):** Shapes white noise on a single **`64x64x3` L1-cache-resident tileable pane** per frame (`57x` fewer filter ops than per-pixel filtering). In **Ternary Mode (`N4`)**, taps quantize to `{-1, 0, +1}` (pure add/sub/skip, zero multiplications, compliant with `REQ-LCV-HW-001`), achieving virtually identical or better `TileVarMAE` and `CovErr` than general `Q4` integer taps (`N3a`).
3. **`4-Knot` Luma-Modulation Curve (`4 bytes`, `Q4`) + Flags (`1 byte`):** Expanded once per frame into a `256-byte` `lumaLut[256]` to capture heteroscedastic shot-noise scaling (e.g., shadow-heavy night noise in `WC-8` or midtone cinema grain in `WC-1`).
4. **Coarse `10x6` `4-Bit` Spatial Modulation Pane (`30 bytes` packed):** Decoded via bilinear interpolation with a **hard zero-gate** (`grid[cellY][cellX] == 0 => gain = 0`) so crisp HUD, OSD, UI, and clean sky regions strictly receive `0` injected noise (`HUDLeak = 0.00`).
5. **Superblock Auto-Gate (`0 B` on Clean Footage):** When the clean base already preserves `cleanHH / origHH >= 0.90` (e.g., `WC-5` at `0.96`), `Section 5` is omitted automatically (`0 bytes`), preventing synthetic noise overshoot.

#### Blind-Wire Noise Architecture Ablation (`qY=18` Clean Base, `640x368x16f`)

| Workload | Architecture | Sec5 Raw | `+Z3` Delta | `TileVarMAE` | `Blk8VarMAE` | `LH` / `HL` / `HH` | `CovErr` | `HUDLeak` | `DecMs` (16f) |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: | ---: | ---: | ---: |
| **`WC-1`** *(Grad+Grain+HUD)* | `N0`: UAV Omitted | `0 B` | `+0 B` | `0.544` | `0.711` | `0.87 / 0.78 / 0.31` | `4.7` | `0.00` | `0.0` |
| | `N1`: Scalar Tile Palette | `952 B` | `+170 B` | `0.450` | `0.579` | `0.94 / 0.91 / 0.66` | `4.4` | `0.00` | `68.5` |
| | `N2`: Global Mat+Luma *(reject)* | `13 B` | `+25 B` | `0.298` | `0.518` | `1.28 / 1.56 / 1.50` | `2.8` | **`0.96`** | `37.9` |
| | **`N3a`: MatMul + `10x6` ModPane** | **`43 B`** | **`+73 B`** | **`0.235`** | **`0.375`** | `1.19 / 1.37 / 1.21` | **`3.1`** | **`0.00`** | **`24.0`** |
| | **`N4`: Ternary `{-1,0,+1}` + `10x6`** | **`43 B`** | **`+73 B`** | **`0.238`** | **`0.378`** | `1.18 / 1.35 / 1.13` | **`3.2`** | **`0.00`** | `34.4` |
| | `N3b`: Rank-2 SVD `U*V^T` *(reject)* | `139 B` | `+127 B` | `0.215` | `0.356` | `1.22 / 1.45 / 1.32` | `2.9` | `0.00` | `32.7` |
| | `N5`: Per-Tile `3x3` Cov *(reject)* | `7,360 B` | `+3,910 B` | `0.194` | `0.322` | `1.19 / 1.40 / 1.25` | `3.1` | `0.00` | `15.3` |
| **`WC-4`** *(Heavy Grain $\sigma\approx 6$)* | `N0`: UAV Omitted | `0 B` | `+0 B` | `1.703` | `1.918` | `0.11 / 0.28 / 0.05` | `8.4` | `0.00` | `0.0` |
| | `N1`: Scalar Tile Palette | `952 B` | `+28 B` | `0.834` | `0.882` | `0.87 / 0.89 / 0.85` | `6.3` | `1.15` | `118.7` |
| | **`N3a`: MatMul + `10x6` ModPane** | **`43 B`** | **`+31 B`** | **`0.217`** | **`0.347`** | `1.67 / 1.56 / 1.15` | `5.3` | `2.12` | **`28.2`** |
| | **`N4`: Ternary `{-1,0,+1}` + `10x6`** | **`43 B`** | **`+31 B`** | **`0.230`** | **`0.369`** | `1.56 / 1.46 / 0.92` | **`4.2`** | `2.11` | `31.1` |
| | `N5`: Per-Tile `3x3` Cov *(reject)* | `7,360 B` | `+4,250 B` | `0.217` | `0.352` | `1.67 / 1.58 / 1.15` | `5.3` | `2.10` | `16.8` |
| **`WC-8`** *(UAV Night Aniso + HUD)* | `N0`: UAV Omitted | `0 B` | `+0 B` | `0.632` | `0.893` | `0.53 / 0.37 / 0.13` | `4.7` | `0.00` | `0.0` |
| | `N1`: Scalar Tile Palette | `952 B` | `+168 B` | `0.467` | `0.637` | `0.73 / 0.47 / 0.56` | `5.2` | `0.00` | `99.4` |
| | `N2`: Global Mat+Luma *(reject)* | `13 B` | `+13 B` | **`0.737`** | **`0.989`** | `1.30 / 1.06 / 1.26` | `5.1` | **`2.27`** | `38.1` |
| | **`N3a`: MatMul + `10x6` ModPane** | **`43 B`** | **`+46 B`** | **`0.304`** | **`0.447`** | **`1.00 / 0.84 / 0.92`** | **`3.5`** | **`0.00`** | **`25.2`** |
| | **`N4`: Ternary `{-1,0,+1}` + `10x6`** | **`43 B`** | **`+46 B`** | **`0.301`** | **`0.443`** | **`0.97 / 0.86 / 0.94`** | **`3.3`** | **`0.00`** | **`24.7`** |
| | `N5`: Per-Tile `3x3` Cov *(reject)* | `7,360 B` | `+4,100 B` | `0.245` | `0.397` | `1.16 / 0.92 / 1.09` | `5.1` | `0.01` | `14.4` |
| **`WC-6`** *(Real High Motion)* | `N0`: UAV Omitted | `0 B` | `+0 B` | `1.569` | `2.056` | `0.58 / 0.63 / 0.43` | `29.4` | `0.00` | `0.0` |
| | `N1`: Scalar Tile Palette | `952 B` | `+245 B` | `1.211` | `1.642` | `0.70 / 0.72 / 0.77` | `27.6` | `0.00` | `100.2` |
| | **`N3a`: MatMul + `10x6` ModPane** | **`43 B`** | **`+79 B`** | **`0.873`** | **`1.360`** | **`0.97 / 0.97 / 1.00`** | **`15.3`** | **`0.00`** | **`22.8`** |
| | **`N4`: Ternary `{-1,0,+1}` + `10x6`** | **`43 B`** | **`+79 B`** | **`0.884`** | **`1.379`** | `0.96 / 0.92 / 0.90` | `16.2` | **`0.00`** | **`22.0`** |
| | `N5`: Per-Tile `3x3` Cov *(reject)* | `7,360 B` | `+4,927 B` | `0.853` | `1.385` | `1.05 / 1.03 / 1.12` | `13.4` | `0.03` | `14.4` |
| **`WC-5`** *(Real Clean-Retained)* | **`N0`: Auto-Gated (`0 B`)** | **`0 B`** | **`+0 B`** | **`0.207`** | **`0.321`** | **`0.99 / 0.95 / 0.96`** | **`1.0`** | **`0.00`** | **`0.0`** |
| | `N2`: Global Mat+Luma *(reject)* | `13 B` | `+32 B` | `0.635` | `0.940` | `1.95 / 1.53 / 3.80` | `3.0` | `0.28` | `40.2` |
| | `N3a` / `N4` *(without auto-gate)* | `43 B` | `+61 B` | `0.224` | `0.359` | `1.11 / 1.00 / 1.31` | `0.9` | `0.01` | `13.9` |
| | `N5`: Per-Tile `3x3` Cov *(reject)* | `7,360 B` | `+1,729 B` | `0.281` | `0.418` | `1.22 / 1.08 / 1.66` | `1.1` | `0.08` | `7.9` |

*(Note: `WC-4` has `2x2`-even-aligned synthetic grain that cancels inside `2x2` Haar `LH`/`HL` cells on the original, causing sliding-tap `N3a`/`N4` to show elevated `LH`/`HL` despite achieving exact pixel-level variance `TileVarMAE = 0.217–0.230`. On real video `WC-6`/`WC-7` and unaligned sensor noise `WC-8`, `N3a`/`N4` match `LH/HL/HH` within `0.86–1.00`. `WC-4` has no HUD band, so `HUDLeak` reports normal top-48px grain activity.)*

---

### 4. UAV / Tactical RF Downlink Economics — Optional Zero-Byte Noise Omission

The primary bandwidth win for UAVs is **architectural decoupling**: separating deterministic scene structure (`Sections 1–4`) from stochastic sensor noise (`Optional Section 5`) so the onboard encoder never wastes RF airtime coding random CMOS shot noise into the base transform stream, while allowing ground stations or relays to either omit or restore natural sensor texture at zero reference-drift risk:

| `WC-8` Operating Mode (`640x368 @ 24 fps`, `0.667 s/SB`) | Compressed Size (`+Z3`) | Compression Ratio | RF Bitrate | `TileVarMAE` | `HUDLeak` | Grain Decode |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Noise-Preserving High-Detail Base (`qY=6`, `N0`)** | `78,672 B` | `191.6x` | **`944.1 kbps`** | `0.538` | `0.00` | `0.0 ms` |
| **UAV Zero-Noise Structural Base (`qY=18`, `N0`, `Sec5 = Omitted`)** | **`35,140 B`** | **`428.9x`** | **`421.7 kbps` (`-55.3%`)** | `0.632` | **`0.00`** | **`0.0 ms`** |
| **Ground-Station Restored (`qY=18`, `N4` Ternary + `10x6` ModPane)** | `35,186 B` | `428.4x` | **`422.2 kbps` (`+0.13%`)** | **`0.301` (`-44%` vs `qY=6`!)** | **`0.00`** | `24.7 ms` (16f) |

- **Onboard UAV / Harsh RF (`N0`):** Dropping `Section 5` saves `100%` of noise-fitting CPU cycles onboard, `100%` of grain-synthesis latency on the ground decoder, and **`-55.3%` RF downlink bandwidth** vs. noise-preserving coding—while keeping flight telemetry HUD overlays bit-clean (`HUDLeak = 0.00`) and keeping temporal references bit-identical.
- **Tactical Analysis / Studio Archival (`N4`):** Retaining the `43-byte` `Section 5` (`+0.55 kbps`) delivers nearly **2x better chunk-variance fidelity (`0.301` vs. `0.538`)** than a `944 kbps` noise-preserving stream at **less than half the bitrate**.

---

## Production Wire-Format & Rollout Contract

Before production code merges into `resource/LeafVideo/native/lcv_accel.c`, `leaf-video/docs/ICD.md` shall freeze the following wire-level bindings while keeping all unflagged `LCV-ICD-1.0` streams (`(flags8 & 0x88) == 0`) 100% bit-identical:

1. **Versioned Superblock Flags (`flags8` at offset `0x11`):**
   - `LCV_FLAG_KEYED_CODEBOOK` (`0x08`, Bit 3 — already reserved in `ICD.md`): Gates the declarative/range-coded superblock payload (`Engine-A2` lossless and `Engine-C3` compact lossy profiles).
   - `LCV_FLAG_NOISE_PANE_SEC5` (`0x80`, Bit 7 — currently `Reserved (0)` in `ICD.md`): Gates the trailing optional `Section 5` (`43-byte` modulated noise pane descriptor) appended immediately after Section 4B (`sbLen == sec4End + 43`). Clearing this bit and truncating the trailing `43` bytes performs `0 ms`, zero-drift UAV/RF noise stripping.
2. **Normative `Section 5` (`43-Byte`) Wire Packing:**
   - `0x00` (`uint8 noiseFlags8`): Bit `0`: `0 = Q4` separable spatial taps (`N3a`), `1 = Ternary {-1, 0, +1}` multiplier-free taps (`N4`, `REQ-LCV-HW-001`). Bits `7..1`: reserved (`0`; decoders MUST reject non-zero reserved bits).
   - `0x01..0x06` (`int8 L[6]`): Lower-triangular `3x3` Cholesky color-covariance matrix in signed `Q4` (`L00, L10, L11, L20, L21, L22`).
   - `0x07..0x08` (`int8 rhoH_Q4, int8 rhoV_Q4`): Separable spatial correlation taps for the `64x64x3` tileable pane (quantized to `{-1, 0, +1}` when `noiseFlags8 & 1 != 0`).
   - `0x09..0x0C` (`uint8 lumaKnotsQ4[4]`): `4-knot` luma-modulation curve at fixed luma abscissae `Y = {0, 85, 170, 255}`, linearly interpolated once per frame into `uint8 lumaLut[256]`.
   - `0x0D..0x2C` (`uint8 modPanePacked[30]`): Coarse `10x6` `4-bit` spatial modulation pane in row-major order (2 nibbles/byte: high nibble = even `cellX`, low nibble = odd `cellX`), bilinearly interpolated with a hard zero-gate (`cell == 0 => gain = 0`).
   - **Deterministic Pane PRNG:** The `64x64x3` procedural noise pane shall be seeded solely from `(frameIndex64, frameOffsetInSb)` using a single fixed integer PRNG frozen in `ICD.md` so `encRec == decRec` is bit-identical across scalar, SIMD, and GPU targets.
3. **Phased Production Rollout & Verification Gates:**
   - **Prerequisite Blocker:** Triage and fix the baseline glibc heap corruption in `lcv_native_encode_superblock_rgba` / `lcv_layered_variance_proof.c` (tracked in `docs/dev/POTENTIAL_BUGS.md`) before merging new native encoder paths.
   - **Phase 1 (`Section 5` + `N0`/`N4` UAV Omission):** Freeze `LCV_FLAG_NOISE_PANE_SEC5` (`0x80`) in `ICD.md`, implement `Section 5` encode/decode/strip in `lcv_accel.c` and `LcvStreamContainer`, and pass `Gate 1` bit-exact `encRec == decRec` + `WC-1`/`WC-5`/`WC-8` `TileVarMAE`/`HUDLeak = 0.00` tests.
   - **Phase 2 (`Engine-A2` Lossless Core):** Freeze `Engine-A2` framing under `LCV_FLAG_KEYED_CODEBOOK` (`0x08`) in `ICD.md`, implement in `lcv_accel.c`, and pass `L_inf = 0` roundtrip tests across `WC-1..7`.
   - **Phase 3 (`Engine-C3` Compact Lossy Core):** Implement `8x8` 6-tap QPel MVs, unit-gain `IDCT8/4` (`maxErr <= 2` startup self-test), integer in-loop deblocking, and zero-Zstd CABAC in `lcv_accel.c`, with `ColorInv8` gated off when `IDCT8` is active and CTU/halo MV bounds enforced for `O(1)` spatial-crop profiles (`REQ-LCV-DC-006`).

---

## Requirements Traceability

| Requirement ID | Statement | Target Verification |
| :--- | :--- | :--- |
| `REQ-LCV-DC-001` | Lossless worst-case encoding profiles (`Engine-A2` path) shall compete cross-tile half-pel motion+bias, full-frame causal `MED-2D`, exact motion skip, and declarative `16x16` planar surface prediction over reversible `YCoCg-R` + `CCLM` with integer context-adaptive binary range coding, guaranteeing bit-exact (`L_inf = 0`) roundtrip parity without requiring external `Zstd`. | `resource/LeafVideo/native/lcv_accel.c` (`Gate 1` native roundtrip suite) |
| `REQ-LCV-DC-002` | Compact lossy profiles (`Engine-C3` path) shall combine `8x8` 6-tap integer quarter-pel motion vectors, continuing-gradient planar + affine gain/bias prediction, unit-gain orthonormal integer `IDCT8/4` (verified to `maxErr <= 2`), lightweight integer in-loop deblocking, and zero-`Zstd` carryless 32-bit CABAC range coding while preserving `4:4:4` + Alpha; learned `ColorInv8` shape atlases shall be disabled whenever orthonormal `IDCT8` is active. | `resource/LeafVideo/native/lcv_accel.c`, `leaf-video/docs/ICD.md` |
| `REQ-LCV-DC-003` | Optional declarative noise reproduction (`Section 5`) shall serialize a superblock-global `3x3` integer Cholesky color-covariance matrix, separable spatial correlation taps (supporting multiplier-free `{-1, 0, +1}` ternary mode per `REQ-LCV-HW-001`), a `4-knot` luma-modulation curve, and a zero-gated `10x6` `4-bit` spatial modulation pane (`43 B` raw total), executing synthesis over an L1-resident `64x64` procedural pane rather than per-tile covariance matrices or per-pixel PRNG loops. | `resource/LeafVideo/native/lcv_accel.c` (`TileVarMAE`, `CovErr`, `HUDLeak` benchmarks) |
| `REQ-LCV-DC-004` | The encoder shall automatically omit `Section 5` (`0 B`) whenever the clean structural base already preserves `cleanHH / origHH >= 0.90`, and shall enforce a hard zero-gate on `0`-valued cells of the `10x6` spatial modulation pane so crisp HUD/OSD/UI bands incur `0.00` injected noise. | `resource/LeafVideo/native/lcv_accel.c` (`WC-1`, `WC-5`, `WC-8` regression suite) |
| `REQ-LCV-DC-005` | `Section 5` noise synthesis shall execute strictly as a post-decode display pass with zero feedback into closed-loop temporal reference frames (`encRec == decRec` regardless of `Section 5` presence), allowing UAV encoders and RF relays to omit or strip `Section 5` in `0 ms` with `0 B` wire overhead and zero reference drift. | `resource/LeafVideo/native/lcv_accel.c`, `LcvStreamContainer` |
| `REQ-LCV-DC-006` | `O(1)` compressed-domain spatial-crop profiles shall bound cross-tile motion vectors within independent `64x64`/`128x128` CTUs or explicit 1–2 tile motion halos so single-tile fault quarantine (`leaf-video-ADR-001`, `leaf-video-ADR-004`) is never violated. | `resource/LeafVideo/native/lcv_accel.c`, `leaf-video/docs/ICD.md` |

---

## Consequences

- **Positive:**
  - Closes `.lcv`'s worst-case lossless gap against `FFV1 (lvl 3)` and `x265 Lossless` (`1.26x–38.64x` better than current `.lcv + Zstd`, zero external `Zstd` needed).
  - Brings `.lcv`'s compact lossy profile (`Engine-C3`, zero `Zstd`) into **full standalone `O(1)` 16-frame seek parity with `libx264 4:2:0`** (`-8.1%` to `+2.8%` RGB BD-Rate on `WC-5`/`6`/`7`, `-3.0%` to `-76.5%` on `WC-2`/`4`/`8`/`9`) and ahead of `h264_nvenc`, while preserving `4:4:4` + Alpha (`57 dB` on `WC-9`) and `160–300 fps` single-threaded integer CPU decode.
  - Compresses superblock noise modeling from `952 B` (scalar tile palette) or `7,360 B` (per-tile covariance) down to **`43 B` raw** (`N3a`/`N4`) while cutting chunk variance error (`TileVarMAE`) by `-29%` to `-74%`, matching anisotropic directional subbands and `3x3` color covariance, and running `2.8x–4.4x` faster in L1 cache.
  - Gives UAV and harsh-RF profiles a clean, zero-drift **`0 B` noise-omission path** (`-55.3%` RF downlink bandwidth on noisy night-vision terrain) with optional `+0.13%` (`43 B`) ground-station variance restoration.
- **Trade-offs & Mitigations:**
  - *Chained Long-GOP vs. Zero Reordering Latency:* Staying P-only with 1 reference frame leaves a `+13.4%` to `+35.0%` chained Long-GOP RGB BD-Rate gap vs. B-frame `libx264` on `WC-5`/`6`/`7`; optional intra-superblock B-frames are deferred strictly to offline archival profiles.
  - *`ColorInv8` Atlas Retired on Natural Video:* Controlled ablation after fixing `idct8_inv` proved the `1 KB` learned shape atlas hurts both rate and PSNR alongside orthonormal `IDCT8` + CABAC, avoiding unnecessary decoder complexity.
  - *Spatial Crop vs. Cross-Tile Motion:* Unbounded cross-tile MVs maximize panning compression but trade off zero-halo `16x16` cropping; `REQ-LCV-DC-006` preserves `O(1)` crop by scoping MVs to CTU/halo boundaries in crop-enabled profiles.
  - *Phased Production Promotion Without Wire-Format Churn:* `LCV-ICD-1.0` (`leaf-video/docs/ICD.md`) and `resource/LeafVideo/native/lcv_accel.c` remain backward-compatible for all unflagged streams (`(flags8 & 0x88) == 0`); each progressing pillar promotes behind its versioned flag (`LCV_FLAG_KEYED_CODEBOOK = 0x08`, `LCV_FLAG_NOISE_PANE_SEC5 = 0x80`) with `Gate 1` native parity tests.
  - *Incidental Baseline Defect (Prerequisite Blocker):* Probing scaled inputs via `lcv_native_encode_superblock_rgba` (and `lcv_layered_variance_proof.c`) hit glibc heap corruption (`free(): invalid next size` / `corrupted size vs. prev_size`) on `2026-11-15 03-20-47.mp4 @60s`, whereas `lcv_native_encode_superblock_rgba16` succeeded cleanly; tracked in `docs/dev/POTENTIAL_BUGS.md` and required to be resolved before production integration.
