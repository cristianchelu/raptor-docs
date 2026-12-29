# ISP Motion Map — the T31's free hardware motion detector

**Status:** proof of concept. Found on 2026-12-12, reading corrected on 2026-12-28; code on the `isp-motion-map`
branches of [raptor-hal](https://github.com/cristianchelu/raptor-hal/tree/isp-motion-map) and
[raptor](https://github.com/cristianchelu/raptor/tree/isp-motion-map).

**Camera:** Xiaomi MJSXJ03HL. T31N, JXQ03P sensor at 2304×1296, main stream 1920×1080, sub stream 640×360 at
25 fps. Thingino master be061df, raptor a6faf5cc. A second camera of the same model confirmed the counter and the coarse grid.

**Corrected on 2026-12-28.** The first version took each byte for one value of a 32×16-pixel block, 255 = still. A byte holds two
counters, for two blocks side by side, and the block size changes with gain. The old test `byte < 128` only looked at the right-hand
block of each pair and missed 12 % of the bytes with movement in them.

## Summary

The T31 ISP's 3D noise reducer (MDNS) counts, for every block of the picture, how many frames it has been still.
It needs that to choose how much temporal filtering each block gets. It writes the counts to rmem by DMA,
every frame.

libimp never exposes them, but they can be read straight from memory:

- **4 bits per block:** 0 = moved in this frame, +1 for every frame without motion, stops at 15;
- **144 × 81 blocks of 16×16 pixels** in good light, down to 72 × 41 blocks of 32×32 in the dark;
- **rewritten every frame**.

Read once per frame, it gives motion and boxes for **about 1.3 % of the CPU**, analysis included. IVS `move`
costs about 4.7 % at its defaults, has a coarser grid, and adds more latency (see below).

![The map with boxes, one person moving (drawn with the first reading, one value per byte)](img/33-mdns-map-boxes.png)

## Layout

All offsets are from the ISP core at 0x13300000. Everything the reader needs is in the MDNS registers.

| register | value (this camera) | meaning |
|---|---|---|
| 0x7820 | 0x02A00000 | luma reference frame (the denoised previous frame, 2304×1296, in rmem) |
| 0x7824 | 0x900 = 2304 | luma reference stride = frame width |
| 0x7828 | 0x02CD9000 | chroma reference frame |
| **0x7830** | **0x02E45800** | **MDNS buffer: the motion map is at +0x48** |
| **0x7834** | **0x48 = 72** | **map row stride: ⌈width / 32⌉ rounded up to 8** |
| **0x7874** | **0x90511010** | **the grid in use: [31:24] columns 144, [23:16] rows 81, [15:8] block height 16, [7:0] block width 16** |
| 0x7878 | 0x000014F1 | [3:0] `sta_inter_en` 1, [7:4] `sta_max_num` 15, [8+] `sta_motion_thres` 20 |
| 0x7814 | 0x00F01100 | [15:12] `sta_group_num` 1 |
| 0x789c | [31:16] 0x510 = 1296 | frame height |
| 0x7b00 | changes constantly | progress counter (two fields that always sum to 64). It ignores motion (\|r\| < 0.06) |

- **Buffer:** ⌈height / 16⌉ + 1 rows of `stride` bytes. Row 0 is a header (zero here); the map starts at row 1, which on this
  sensor is `buffer + 0x48`.
- **Packing:** two blocks per byte, the low 4 bits are the left one. Block (c, r) is in byte `r × stride + c / 2`.
- **The grid changes while the camera runs.** The driver picks the block size by gain (`16 16 16 16 30 30 30 30 30` in this sensor's day
  tuning, rounded up to a multiple of 4). Seen here: 16, 20, 24, 28 and 32 px, several within a second when a lamp went off. **Read
  0x7874 with every map.** A coarser grid leaves the rest of the buffer untouched, and those old counts look like motion.
- **Names:** the `sta_*` names are symbols in tx-isp-t31.ko. They fit what the counter does; changing them was not tried.
- **Credit:** this layout rule is the one [open-tx-isp](https://github.com/Lu-Fi/open-tx-isp) programs in
  `tx_isp_mdns_layout_build()`, where the region is called the MDNS "reference" banks. Neither open-tx-isp nor
  openimp reads it as motion.
- **Banks:** with `isp_memopt = 1`, as on this camera, there is one buffer. With `isp_memopt = 0` the driver sets up four, and each
  holds a map of its own on a grid shifted by half a block (measured on 2026-12-29):

  | address | stride | grid register | shift | map starts at |
  |---|---|---|---|---|
  | 0x7830 | 0x7834 | 0x7874 | none | row 1 |
  | 0x7840 | 0x7844 | 0x788c | half a block down | row 0 |
  | 0x7848 | 0x784c | 0x78a4 | half a block right | row 0 |
  | 0x7850 | 0x7854 | 0x78bc | half a block down and right | row 0 |

  - `sta_group_num` seems to select how many are used. This sensor's tuning has 1 for day and 3 for night: by day only the first bank
    was updated, at night all four. With `isp_memopt = 1` the driver forces it to 1. The value 2 was not seen.
  - All four count the same way: 4.7 million changes between consecutive frames, all +1 or back to 0 (60 s in night mode, a person
    spinning on an office chair).
  - The first bank was updated both by day and at night, and it is the only one the reader uses. The reader itself was not run with
    `isp_memopt = 0`.
- **After the map:** three zero rows, then an unrelated striped table.
- **Coverage:** the map covers the full sensor frame, and may reach past it (41 rows of 32 px are 1312 for a height of 1296). Neither
  framesource crops on this camera, so block (c, r) starts at sensor pixel (c × width, r × height) of a block.
- **The driver ignores it:** tx-isp-t31.ko only ever writes MDNS registers (up to offset 0x7aec). It reads
  statistics back for AE, AWB, AF, WDR, ADR and defog, but never for MDNS.

## Behaviour

- **Counting.** 60 s at 25 fps: all 6,900 rises were +1, all 708 drops went to 0, and 0 to 15 took 600 ms. Night mode counts
  the same way.
- **Moving.** rvd counts a block as moving if it moved within the last `threshold` frames (8).
- **Light changes.** While the grid changes, nearly every block reads as moving, until about 0.7 s after the last change. rvd reports
  nothing for `settle_ms`.
- **Direction.** A moving thing leaves a trail of rising counts behind it (a motion history image), so the slope of the counts
  shows which way it went. These are not motion vectors.
  - Tested with one person moving left, right, up and down in one room, against block matching on the pictures: right in 68 of 69
    passes in lamp light, and 15 of 16 in night mode (9 of those 16 under IR alone, 8 right).
  - The length of the trail gives a rough speed: within a factor of 1.5 for 84 % of the patches, from one recording.
  - Not used in rvd.
- **Timing.** The ISP rewrites the map row by row while it processes each frame. That is a ~10 ms burst every
  40 ms at 25 fps, followed by ~30 ms of quiet.
  - Reads clocked off the stream1 encoder tear (mix two frames' rows) 25 % of the time at 0 ms delay, 21 % at
    6 ms, 4 % at 12 ms, 20 % at 18 ms and 0.4 % at 24 ms.
  - A torn read still holds two consecutive valid maps, so it is harmless for motion.
- **Validation of the first reading.** For 30 s a person moved in view and held still in between. Ground truth was the change in
  32×32-pixel block means of the luma reference between samples 0.4 s apart. Against that, the inverted bytes
  correlated at **r = 0.69 per byte**. Not repeated with the corrected reading.
- **Probe stimuli don't count as motion.**
  - The first probe used a static scene plus `set-hflip` toggles, and the map did not change. Use real motion.
  - An ISP privacy mask (`IMP_ISP_Tuning_SetMask` on chn1) is applied after MDNS, so it never shows in the map.

![Ground truth (left), the map while moving (middle, first reading, one value per byte; the table below the map is unrelated), the map while still (right)](img/33-mdns-map-vs-ground-truth.png)

## Cost

| | CPU (% of the single core) |
|---|---|
| one read of the 5,832-byte map (uncached mapping) | ≈ 0.23 ms per read |
| one read per frame, 25/s | ≈ 0.6 % |
| reads + grouping + boxes, corrected (144×81 blocks), 25 s, quiet room, rvd's thread in a test program | **1.3 %** |
| the same with the first reading (72×81), in rvd, 60 s with motion | 0.95 % |
| first version, polling every 8 ms | 3.0 % |

The buffer is mapped uncached (`O_SYNC`), because the ISP writes it by DMA. Each word load goes to DRAM, so the
cost is the reads themselves: read once per frame, not in a polling loop.

## Why not IVS `move`?

These numbers were measured on the same camera with libimp's IVS `move` (4×4 grid, sensitivity 3). The stimulus
was a moving ISP-mask block, and CPU was measured per thread.

| config | rvd CPU vs no IVS | `IVS(2)-ivs_proc` | latency, median |
|---|---|---|---|
| skip 1 | +8.3 % | 4.4 % | 65 ms |
| skip 2 | +6.7 % | 3.1 % | 106 ms |
| skip 5 (default) | +4.7 % | 1.7 % | 221 ms |
| skip 10 | +3.9 % | 0.9 % | 149 ms |
| 8×6 grid, skip 1 | +12.3 % | 9.1 % | 63 ms |
| 13×4 grid, skip 1 (49 px cells) | +52 % | 50 %, drops frames | 288 ms |

**What `move` is.**
- It is libimp software running on the MXU2 SIMD unit, which Ingenic calls the "MXU2.0 IVS Engine".
- `move_detect`, `CalcSum` and the morphology filters issue `subuab`, `cltub`, `minub` and `dotpu*`.
- `touch /tmp/closesimd` forces the scalar path: 4.3 % → 20.6 % of the core (×4.8).
- It compares frame t with t−3 and only on evaluated frames, so skip 5–10 misses a change that happens once.
- Its size floor is an absolute pixel count: a 16 px object needs sensitivity 4, and 8 px is never found.

**Where it is weaker.** The map is finer (144×81 against 4×4) and covers the full frame. Its CPU cost doesn't grow
with skip, grid or ROI count, and it updates every frame.

## In raptor (proof of concept)

- **raptor-hal:** `isp_read_motion_map` unpacks the map to one byte per block (0–15) and fills in the grid it was written with.
  `isp_get_motion_map_info` returns the current grid and frame size, or -EAGAIN while the 3D-NR is not running. Both are T31 only;
  other SoCs answer `RSS_ERR_NOTSUP`.
- **rvd, the thread** (`rvd_motion_map_thread.c`): it runs beside any `[motion]` algorithm and reads the map
  `delay_ms` after each stream1 frame.
- **rvd, the boxes** (`rvd_motion_map.c`, host-tested):
  - groups moving blocks, bridging `gap` still blocks;
  - keeps the 8 largest boxes in stream1 pixels;
  - drops boxes that sit inside a bigger one.
- **Config:** a `[motion_map]` section (see [23-rss-config.md](23-rss-config.md)).
- **Commands:** `motion-map-status`, `motion-map`, `motion-map-set` and `motion-map-stats` (see
  [29-raptorctl-reference.md](29-raptorctl-reference.md)).
- **Web UI demo:** a canvas overlay on the WebRTC preview (thingino-firmware branch `isp-motion-map`) shades the
  moving blocks and draws the boxes.

## Open questions

- **3D-NR off:** the map should stop updating. Not tested.
- **Other sensors and resolutions:** the geometry is read from registers, but only 2304×1296 on two cameras of one model was seen.
- **Other SoCs:** the T40/T41 MDNS has a reference buffer at ISP core + 0xf000 (per openimp); is there a map
  there too? The T23 and C100 drivers have the same `sta_*` names, so they may have it; not tried.
  Asked in [open-tx-isp issue 18](https://github.com/opensensor/open-tx-isp/issues/18).
- **End-to-end latency:** motion to box is not measured. The estimate is under one frame plus the encoder
  hand-out plus `delay_ms`.
- **Next uses:** feeding rmd (as `[motion] algorithm`?), a rod overlay, and crop-and-detect, where the map
  picks the region a detector looks at.
