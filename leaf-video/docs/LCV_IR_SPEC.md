# LCV-IR v1.1 Wire Specification (`LCV-IR-1.1`, MIT)

> **Status:** Normative (`leaf-video-ADR-002`, `leaf-video-ADR-004`)
> **License:** MIT (`leaf-video/LICENSE`)
> **Target:** Embedded IR lower-face / mouth tracking microcontrollers (Seeed Studio XIAO ESP32-S3 Sense, RP2350, Cortex-M) over Wi-Fi UDP or USB-CDC Serial.

---

## 1. Design Goals

`LCV-IR` is an ultra-lean monochrome (`Y8`) embedded derivative of `LCV-ICD-1.0` (`leaf-video/docs/ICD.md`). It retains the core Hilbert-curve Gray-coded MSB bitplane architecture while adding **per-tile spatial foveation (`16x16` / `8x8` / `4x4`)** and eliminating 4K desktop container overhead (`64 B` headers, `9 B/tile` `SEC-DED` directories, `YCoCg-R` chroma/alpha) to minimize:
1. **Radio airtime & heat** (`1–2` UDP datagrams/frame at `240x240 @ 60 fps`, preserving `6`-bit smooth shading for cheek puff and smile folds while downsampling peripheral cheeks `4x–16x`).
2. **SRAM footprint** (zero `malloc`, zero PSRAM required; fits entirely in ESP32-S3 internal DRAM).
3. **Glass-to-PC latency** (`< 2–4 ms`, zero TCP head-of-line blocking, independent self-describing per-datagram decode).

---

## 2. Datagram Layout (Little-Endian)

Every `LCV-IR` datagram is self-describing and independently decodable:

```text
+--------------------------------------------------+
| 12-byte Datagram Header (lcv_ir_pkt_hdr_t)       |
+--------------------------------------------------+
| ceil(tileCount / 4) bytes: 2-bit Tile Directory  |
+--------------------------------------------------+
| Variable-length Tile Payloads (tile 0 .. N-1)    |
+--------------------------------------------------+
```

### 2.1 Datagram Header (`12 bytes`, 32-bit aligned)

| Offset | Type | Field | Description |
| :---: | :--- | :--- | :--- |
| `0` | `uint8` | `magic0` | ASCII `'L'` (`0x4C`) |
| `1` | `uint8` | `magic1` | ASCII `'I'` (`0x49`) |
| `2` | `uint16` | `frameSeq` | Monotonic frame sequence counter (wraps modulo `65536`) |
| `4` | `uint8` | `widthTiles` | Frame width in `16x16` tiles (`1..64`, pixel width `= widthTiles * 16`) |
| `5` | `uint8` | `heightTiles` | Frame height in `16x16` tiles (`1..64`, pixel height `= heightTiles * 16`) |
| `6` | `uint16` | `startTileIdx` | Raster index of the first tile in this datagram (`0 .. totalTiles - 1`) |
| `8` | `uint16` | `tileCount` | Number of tiles in this datagram (`>= 1`, `startTileIdx + tileCount <= totalTiles`) |
| `10` | `uint8` | `flags` | Bits `2..0`: `lsbSplit` (`0..4`); Bit `3`: `isLastPacket`; Bits `7..4`: protocol version (`1`) |
| `11` | `uint8` | `crc8` | CRC-8 (polynomial `0x07`, init `0x00`) over header bytes `0..10` followed by all payload bytes `12..pktLen-1` |

Decoders **shall** fail closed (`S-004`) if `pktLen < 12`, magic mismatches, version `!= 1`, `lsbSplit > 4`, `widthTiles == 0` or `heightTiles == 0`, `tileCount == 0`, `startTileIdx + tileCount > widthTiles * heightTiles`, CRC-8 mismatches, an unknown `EXTENDED` `subTag` is encountered, or any tile payload overruns `pktLen`.

### 2.2 2-Bit Tile Directory & Extended Sub-Tags

Packed LSB-first, `4` tiles per byte (`dirBytes = (tileCount + 3) >> 2`). Tile `k` (`0 <= k < tileCount`) has mode:

```text
mode = (dir[k >> 2] >> ((k & 3) * 2)) & 0x03
```

| Mode | Name | Payload Size | Semantics |
| :---: | :--- | :--- | :--- |
| `0` (`00`) | `LCV_IR_MODE_SKIP` | `0 B` | Temporal clean ACK: retain previous reconstructed `16x16` tile unchanged. |
| `1` (`01`) | `LCV_IR_MODE_UNIFORM` | `1 B` | Constant luma fill: all `256` pixels in the tile equal `val8`. |
| `2` (`10`) | `LCV_IR_MODE_INTRA` | `2 B` + planes | Full `16x16` spatial Hilbert-ordered Gray-coded MSB bitplanes (`numPlanes = 8 - lsbSplit`). |
| `3` (`11`) | `LCV_IR_MODE_EXTENDED` | `1 B` `subTag` + body | Self-describing foveated or temporal-delta tile selected by `subTag`. |

#### `LCV_IR_MODE_EXTENDED` Sub-Tags (`1 B`)

| `subTag` | Name | Body Format | Semantics |
| :---: | :--- | :--- | :--- |
| `0x00` | `LCV_IR_EXT_DELTA_16X16` | `2 B` `planeModes16` + 256-bit planes | Full `16x16` temporal XOR-residual Hilbert+Gray bitplanes against `prevRecon`. |
| `0x01` | `LCV_IR_EXT_INTRA_8X8` | `2 B` `planeModes16` + 64-bit planes | `2x2` box-averaged `8x8` spatial Hilbert+Gray bitplanes (mid-periphery cheeks/folds). |
| `0x02` | `LCV_IR_EXT_DELTA_8X8` | `2 B` `planeModes16` + 64-bit planes | `2x2` box-averaged `8x8` temporal XOR-residual Hilbert+Gray bitplanes against `prevRecon`. |
| `0x03` | `LCV_IR_EXT_RAW_4X4` | `2 * numPlanes` bytes | `4x4` box-averaged `4x4` tightly packed LSB-first `numPlanes`-bit raster samples (`10 B` at 5-bit, `12 B` at 6-bit, `16 B` at 8-bit). |
| `0x04..0xFF` | Reserved | — | Decoders **shall** fail closed (`S-004`). |

---

## 3. Bitplane & Foveated Tile Coding

Let `s = lsbSplit` (`0 <= s <= 4`) and `numPlanes = 8 - s` (`4..8`).

### 3.1 Full-Resolution `16x16` (`INTRA` and `EXT_DELTA_16X16`)

1. **Quantization & Gray Code:**
   - For each pixel `y` in `0..255`: `q = y >> s`, `g = q ^ (q >> 1)`.
   - For `INTRA`, the `256` Hilbert-ordered symbols are `sym[h] = g_cur[h]`.
   - For `EXT_DELTA_16X16`, `sym[h] = g_cur[h] ^ g_prevRecon[h]`.
2. **Plane Mode Header (`uint16_t planeModes16`, little-endian):**
   - Plane `p` (`0 <= p < numPlanes`) has 2-bit mode `(planeModes16 >> (p * 2)) & 0x03`:
     - `0` (`LCV_IR_PLANE_ZERO`): `0 B` — all `256` bits are `0`.
     - `1` (`LCV_IR_PLANE_ONE`): `0 B` — all `256` bits are `1`.
     - `2` (`LCV_IR_PLANE_RLE`): `1 B` `runCount` (`1..30`) + `runCount` encoded 1-runs (`(gNib << 4) | lNib`, with optional extension bytes when `gNib == 15` or `lNib == 15`).
     - `3` (`LCV_IR_PLANE_RAW32`): `32 B` — raw 256-bit bitmap (`8` little-endian `uint32_t` words).
3. **Reconstruction (Drift-Free Midpoint Rounding):**
   - `y_out = (s == 0) ? q_out : ((q_out << s) | (1 << (s - 1)))`.

### 3.2 Mid-Periphery `8x8` (`EXT_INTRA_8X8` and `EXT_DELTA_8X8`)

1. **Box Averaging (`+6 dB` SNR):** Each `8x8` sample `(bx, by)` averages the corresponding `2x2` pixel block with rounding: `(p00 + p01 + p10 + p11 + 2) >> 2`.
2. **64-Bit Hilbert Bitplanes:** Uses the canonical `8x8` Hilbert curve (`d = 0..63`) and the same `planeModes16` header:
   - `0` (`ZERO`): `0 B`; `1` (`ONE`): `0 B`.
   - `2` (`RLE`): `1 B` `runCount` (`1..7`) + `runCount` 1-runs (strictly `< 8 B`).
   - `3` (`RAW8`): `8 B` — raw 64-bit bitmap (`2` little-endian `uint32_t` words).
3. **Temporal Reference & Reconstruction:** For `EXT_DELTA_8X8`, `prevQ` is computed from the `2x2` box average of `prevRecon` at `(bx, by)` shifted right by `s`. Each reconstructed `y_out` fills the `2x2` block `[2*bx..2*bx+1, 2*by..2*by+1]` in `prevRecon` / output frame.

### 3.3 Outer-Periphery `4x4` (`EXT_RAW_4X4`)

1. **Box Averaging (`+12 dB` SNR):** Each `4x4` sample `(bx, by)` averages the corresponding `4x4` pixel block with rounding: `(sum16 + 8) >> 4`, quantized to `q = avg >> s`.
2. **Packed Bitstream (`2 * numPlanes` bytes):** The `16` quantized values in raster order (`i = 0..15`, `by = i >> 2`, `bx = i & 3`) are packed LSB-first, `numPlanes` bits per sample (`bitPos = i * numPlanes + b`, byte `bitPos >> 3`, bit `bitPos & 7`).
3. **Reconstruction:** Each reconstructed `y_out` fills the `4x4` block `[4*bx..4*bx+3, 4*by..4*by+3]` in `prevRecon` / output frame.

---

## 4. Rolling Intra-Refresh (Zero-Keyframe Packet-Loss Healing)

To prevent indefinite drift after UDP packet loss without emitting keyframe bitrate spikes, encoders **shall** designate at least one tile row per frame as an intra-refresh row:

```text
isRefreshRow = (tileRow == (frameSeq % heightTiles))
```

On intra-refresh rows, `LCV_IR_MODE_SKIP`, `LCV_IR_EXT_DELTA_16X16`, and `LCV_IR_EXT_DELTA_8X8` are forbidden; the encoder **shall** emit only `LCV_IR_MODE_UNIFORM`, `LCV_IR_MODE_INTRA`, `LCV_IR_EXT_INTRA_8X8`, or `LCV_IR_EXT_RAW_4X4`. Any dropped UDP packet self-heals completely within `heightTiles` frames (`<= 250 ms` at `60 fps` for `240x240`).

---

## 5. Transport Framing

- **Wi-Fi UDP (`LCV-IR/UDP`):** Send each `LCV-IR` datagram directly as one UDP payload (`<= 1,380 B` recommended to avoid IP fragmentation).
- **USB-CDC Serial (`LCV-IR/CDC`):** Prefix each `LCV-IR` datagram with `4` bytes: `0xAA, 0x55, (uint8_t)(len & 0xFF), (uint8_t)(len >> 8)`.
