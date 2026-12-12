# ISP Motion Map — the T31's free hardware motion detector

**Status:** proof of concept. Found and measured on one camera on 2026-12-12; code on the `isp-motion-map`
branches of [raptor-hal](https://github.com/cristianchelu/raptor-hal/tree/isp-motion-map) and
[raptor](https://github.com/cristianchelu/raptor/tree/isp-motion-map).

**Camera:** Xiaomi MJSXJ03HL. T31N, JXQ03P sensor at 2304×1296, main stream 1920×1080, sub stream 640×360 at
25 fps. Thingino master be061df, raptor a6faf5cc.

## Summary

The T31 ISP's 3D noise reducer (MDNS) already decides, for every block of every frame, whether the scene moved.
It needs that to choose how much temporal filtering each block gets. It writes those decisions to rmem by DMA,
every frame.

libimp never exposes them, but they can be read straight from memory:

- a **72 × 81 map**, one byte per 32×16-pixel block of the full sensor frame;
- **255 = still**, lower = moving;
- **rewritten every frame**.

Read once per frame, it gives motion and boxes for **about 1 % of the CPU**, analysis included. IVS `move`
costs about 4.7 % at its defaults, has a coarser grid, and adds more latency (see below).

![The map with boxes, one person moving](img/33-mdns-map-boxes.png)

## Layout

All offsets are from the ISP core at 0x13300000. Everything the reader needs is in the MDNS registers.

| register | value (this camera) | meaning |
|---|---|---|
| 0x7820 | 0x02A00000 | luma reference frame (the denoised previous frame, 2304×1296, in rmem) |
| 0x7824 | 0x900 = 2304 | luma reference stride = frame width |
| 0x7828 | 0x02CD9000 | chroma reference frame |
| **0x7830** | **0x02E45800** | **MDNS buffer: the motion map is at +0x48** |
| **0x7834** | **0x48 = 72** | **map row stride: ⌈width / 32⌉ rounded up to 8** |
| 0x789c | [31:16] 0x510 = 1296 | frame height → rows = ⌈1296 / 16⌉ = 81 |
| 0x7b00 | changes constantly | progress counter (two fields that always sum to 64). It ignores motion (\|r\| < 0.06) |

- **Map:** the buffer is ⌈height / 16⌉ + 1 rows of `stride` bytes. Row 0 is a header (zero here), and rows 1…81
  hold the map, ⌈width / 32⌉ = 72 bytes each. On this sensor the map starts at `buffer + 0x48`, which is one row
  in.
- **Credit:** this layout rule is the one [open-tx-isp](https://github.com/Lu-Fi/open-tx-isp) programs in
  `tx_isp_mdns_layout_build()`, where the region is called the MDNS "reference" banks. Neither open-tx-isp nor
  openimp reads it as motion.
- **Banks:** with `isp_memopt = 0` the driver sets up four banks (0x7830/40/48/50). With `isp_memopt` set, as on
  this camera, all four point at one buffer. Which bank holds the newest map in the four-bank case is untested.
- **After the map:** three zero rows, then an unrelated striped table.
- **Coverage:** the map covers the full sensor frame. Neither framesource crops on this camera, so block (c, r)
  maps linearly to stream pixels.
- **The driver ignores it:** tx-isp-t31.ko only ever writes MDNS registers (up to offset 0x7aec). It reads
  statistics back for AE, AWB, AF, WDR, ADR and defog, but never for MDNS.

## Behaviour

- **Values.** Anything from 0 to 255 occurs. A still scene is almost entirely 255. A moving object shows as its
  silhouette, with the strongest motion near 0. rvd counts a block below 128 as moving.
- **Timing.** The ISP rewrites the map row by row while it processes each frame. That is a ~10 ms burst every
  40 ms at 25 fps, followed by ~30 ms of quiet.
  - Reads clocked off the stream1 encoder tear (mix two frames' rows) 25 % of the time at 0 ms delay, 21 % at
    6 ms, 4 % at 12 ms, 20 % at 18 ms and 0.4 % at 24 ms.
  - A torn read still holds two consecutive valid maps, so it is harmless for motion.
- **Validation.** For 30 s a person moved in view and held still in between. Ground truth was the change in
  32×32-pixel block means of the luma reference between samples 0.4 s apart. Against that, the inverted map
  correlates at **r = 0.69 per block**.
- **Probe stimuli don't count as motion.**
  - The first probe used a static scene plus `set-hflip` toggles, and the map did not change. Use real motion.
  - An ISP privacy mask (`IMP_ISP_Tuning_SetMask` on chn1) is applied after MDNS, so it never shows in the map.

![Ground truth (left), the map while moving (middle, 72-byte rows; the table below the map is unrelated), the map while still (right)](img/33-mdns-map-vs-ground-truth.png)

## Cost

| | CPU (% of the single core) |
|---|---|
| one read of the 5,832-byte map (uncached mapping) | ≈ 0.23 ms per read |
| one read per frame, 25/s | ≈ 0.6 % |
| reads + grouping + boxes, rvd thread, measured over 60 s with motion | **0.95 %** |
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

**Where it is weaker.** The map is finer (72×81 against 4×4) and covers the full frame. Its CPU cost doesn't grow
with skip, grid or ROI count, and it updates every frame.

## In raptor (proof of concept)

- **raptor-hal:** `isp_get_motion_map_info` returns cols, rows, block and frame size from the registers above, or
  -EAGAIN while the 3D-NR is not running. `isp_read_motion_map` copies the map. Both are T31 only; other SoCs
  answer `RSS_ERR_NOTSUP`.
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

- **Night and IR mode, high gain:** the 3D-NR thresholds move with gain, so the map's sensitivity probably does
  too.
- **3D-NR off:** the map should stop updating. Not tested.
- **Other sensors and resolutions:** the geometry is read from registers, but only 2304×1296 was seen.
- **Other SoCs:** the T40/T41 MDNS has a reference buffer at ISP core + 0xf000 (per openimp); is there a map
  there too? T23 and the rest are unknown.
- **End-to-end latency:** motion to box is not measured. The estimate is under one frame plus the encoder
  hand-out plus `delay_ms`.
- **Next uses:** feeding rmd (as `[motion] algorithm`?), a rod overlay, and crop-and-detect, where the map
  picks the region a detector looks at.
