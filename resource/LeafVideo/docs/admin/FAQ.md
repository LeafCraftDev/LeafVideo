# LeafVideo — Frequently Asked Questions (FAQ)

## What is `.lcv` (`V_LCV1`) and how does it differ from H.264/HEVC or PNG sequences?
`LeafVideo` (`.lcv`, `LCV-ICD-1.0`) is a bit-exact mathematically lossless (`PSNR = inf`) planar video container using `O(1)` `256 B`-aligned tile slabs, `SubGreen` color decorrelation, temporal `XOR` delta prediction, and `Zstd`/`LZ4` compression—supporting instant zero-reencode `crop` and `strip` edits.

## How do I verify my `LeafVideo` installation?
Run `lcv_cli --self-test` to execute the built-in round-trip bit-exactness, `CRC32C`, and `[72, 64]` `SEC-DED` parity gate.

## How do I open an `.lcv` recording in DaVinci Resolve, Premiere, or FFmpeg?
Run `lcv_cli export-carrier <input.lcv> <output.mov>` for a zero-transcode carrier or use the native NLE reader plugin.
