# LeafVideo Support Matrix

Canonical host OS, SIMD/GPU architecture, recorder, and NLE compatibility matrix for **LeafVideo** (`.lcv` / `V_LCV1` lossless planar spatial-temporal video container & `lcv_cli`).

---

## Host OS, Architecture & NLE Compatibility Matrix

| Environment / Integration | Supported Versions / Targets | Capabilities | Status |
|---|---|---|---|
| **Linux / Windows / macOS (`lcv_cli`)** | `x86_64` (`AVX2` / `AVX-512`), `ARM64` (`NEON`) | Native C++20 `lcv_cli` (`encode`, `decode-raw`, `crop`, `strip`, `export-carrier`, `--self-test`) | **Tier-1 Supported** |
| **OBS Studio** | OBS Studio 30+ | Real-time `OBS_REALTIME_LOSSLESS` `.lcv` recording output plugin | **Tier-1 Supported** |
| **DaVinci Resolve / Premiere / Blender / FFmpeg** | Resolve 18/19+, FFmpeg 6/7+ | Zero-reencode `export-carrier` (`MOV`/`MKV`) and native `.lcv` reader | **Supported** |
| **Java / JVM Bindings (`leaf-video`)** | Java 21+ (Minecraft `1.21.x` – `26.3` replay/capture pipelines) | JNI/Panama bridge to `V_LCV1` (`LCV-ICD-1.0`) | **Supported** |
