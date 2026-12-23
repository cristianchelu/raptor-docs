# Raptor Streaming System -- Configuration Reference

Complete reference for `/etc/raptor.conf`. All daemons share this
single INI file. An example with all options (commented out) ships in
`config/raptor.conf` in the raptor repo.

---

## 1. File Format

**INI format** with `[section]` headers and `key = value` pairs.

- **Comments:** `#` or `;` at the start of a line. Inline comments
  use ` #` (space before hash).
- **Booleans:** `true`/`false`, `yes`/`no`, `on`/`off`, `1`/`0`
  (case-insensitive).
- **Integers:** Decimal or `0x` hex prefix.
- **Max lengths:** Line 512 chars, section name 64, key 64, value 256.
  A line over the limit is rejected whole with a warning (never
  silently truncated into a shorter value plus a bogus next line).
- **Default path:** `/etc/raptor.conf` (compile-time `RSS_CONFIG_PATH`).
  Override with `-c <path>` on any daemon.

### Auto-Population

When a daemon reads a key that doesn't exist, the default value is
inserted into the in-memory config. This means `config-get-section`
via raptorctl always shows resolved values, even for keys never
explicitly set.

### Save Semantics

`rss_config_save()` (triggered by `raptorctl config-save`) edits the
on-disk file in place, line by line: only keys modified at runtime
(dirty flag) are touched. A modified key's line is regenerated in
place, keeping its inline comment; new keys are inserted at the end
of their section, new sections are appended at end of file. Comments,
blank lines, and unknown content survive every save, so a
hand-maintained `/etc/raptor.conf` keeps its documentation intact.

A save with nothing dirty does not write at all: a `config save`
broadcast costs one flash write per daemon that actually has changes,
not one per daemon. Editing only dirty keys also prevents one daemon
from clobbering another daemon's sections. Uses `flock()` on a
`.lock` sidecar file for inter-daemon serialization. Writes are
atomic (write to `.tmp`, fsync, rename over original).

---

## 2. Command-Line Flags

All daemons accept the same flags via `rss_daemon_init()`:

| Flag | Description | Default |
|------|-------------|---------|
| `-c <file>` | Config file path | `/etc/raptor.conf` |
| `-f` | Foreground (no fork, log to stderr) | off |
| `-d` | Debug logging (sets level to TRACE) | off |
| `-v` | Print version and exit | -- |
| `-h` | Print help and exit | -- |

Startup sequence: parse args, load config, re-init logging from
`[log]` section (with `-d`/`-f` overrides), daemonize, write PID to
`/var/run/rss/<name>.pid`, install signal handlers, apply CPU
affinity/scheduling from the daemon's own section.

---

## 3. Common Control Commands

Every daemon handles these via `rss_ctrl_handle_common()`:

| Command | Description |
|---------|-------------|
| `config-get` | Read a single config key |
| `config-get-section` | Dump all keys in a section |
| `config-save` | Write running config to disk (dirty merge) |
| `set-affinity` | Pin daemon to a CPU core at runtime |
| `get-affinity` | Query current CPU affinity and scheduling |

---

## 4. Configuration Sections

### `[system]`

Video producer selection for RVD.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `video_backend` | string | `imp` | `imp` (Ingenic SDK pipeline, the default — an omitted key behaves identically) or `v4l2` (opt-in V4L2 NV12 capture → DMA-BUF → OpenIMP H.264, currently a T41 main-stream path) |
| `video_device` | string | `/dev/video0` | Capture device for the V4L2 backend |
| `vui_full_range` | bool | `true` | Correct the SPS VUI to declare full-range video. The ISP hands the encoder full-range pixels (coded luma spans 0–255) but the encoder's VUI declares limited range, so a spec-honoring player rescales 16–235 and clips both ends. Length-preserving single-bit edit at frame fetch, both codecs |
| `vui_matrix` | string | `smpte170m` | Colour matrix to declare in the SPS VUI: `smpte170m`/`bt601` (6), `bt470bg` (5), `bt709` (1), `unspecified` (2), or `keep` (leave the encoder's value). The ISP converts with its BT.601 full-range table (firmware boot default; nothing in the stack reprograms it) while the encoder declares BT.709, so players reconstruct hues with the wrong matrix |

The V4L2 backend requires a build with `V4L2_OPENIMP=1` (raptor and
raptor-hal); a default build rejects `video_backend = v4l2` at startup
with an explicit diagnostic rather than falling back silently. Its
surface is deliberately small in this first tranche: stream0 H.264
only — sub-stream, JPEG, OSD and IVS are disabled with a warning —
and the control socket answers status/read-only queries plus
`request-idr`, returning an explicit "not supported by the V4L2
backend" for everything else so no command can reach uninitialized
SDK state. Keyframe truth is derived from the H.264 bitstream itself
and verified against the ring's key flag.

### `[sensor]`

Sensor hardware configuration for RVD. All values auto-detected from
`/proc/jz/sensor/` if omitted.

For multi-sensor setups, replace `[sensor]` with `[sensor0]` and add
`[sensor1]` (and optionally `[sensor2]`). Multi-sensor requires
`width` and `height` to be set explicitly since procfs doesn't
report them with per-sensor drivers.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `name` | string | auto | Sensor driver name (e.g. `gc4653`) |
| `i2c_addr` | int | auto | Sensor I2C address |
| `i2c_adapter` | int | auto (fallback 0) | I2C bus number |
| `sensor_id` | int | `0` | Sensor ID for multi-sensor |
| `fps` | int | auto (fallback 25) | Sensor frame rate |
| `rst_gpio` | int | `-1` (auto) | Sensor reset GPIO |
| `pwdn_gpio` | int | `-1` (auto) | Sensor power-down GPIO |
| `power_gpio` | int | `-1` | Sensor power GPIO |
| `boot` | int | auto (fallback 0) | Boot mode: 0=linear, 1=WDR, 2=60fps crop (T40/T41) |
| `mclk` | int | auto (fallback 1) | Clock source: 0=MCLK0, 1=MCLK1, 2=MCLK2 (T40/T41) |
| `video_interface` | int | auto (fallback 0) | Video interface type (MIPI/DVP) |
| `width` | int | `0` | Sensor width (required for multi-sensor) |
| `height` | int | `0` | Sensor height (required for multi-sensor) |
| `dual_mode` | string | platform default | T40 dual-sensor ISP input mode, read from `[sensor0]` only: `allcached` (default), `singlecached`, `direct`, `select`, `bypass` |
| `dual_select` | int | `0` | T40 `select` mode: index of the sensor the ISP outputs |
| `antiflicker` | int | `2` | Anti-flicker: 0=off, 1=50Hz, 2=60Hz |
| `low_latency` | bool | `false` | Encoder immediate output (~100ms savings) |

---

### `[mipi_switch]`

MIPI switch GPIO control for T23 multi-sensor setups.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable MIPI switch control |
| `switch_gpio` | int | `0` | GPIO controlling MIPI switch chip |
| `main_gstate` | int | `0` | GPIO state to select main sensor |
| `sec_gstate` | int | `1` | GPIO state to select secondary sensor |
| `switch_gpio2` | int | `0` | Second MIPI switch GPIO |

---

### `[stream0]` / `[stream1]`

Video stream encoder configuration for RVD. Two streams per sensor.
For multi-sensor, use `[sensor1_stream0]`, `[sensor1_stream1]`, etc.

| Key | Type | Default (stream0 / stream1) | Description |
|-----|------|-----------------------------|-------------|
| `enabled` | bool | `true` | Enable this stream (stream1 only) |
| `width` | int | sensor_w / `640` | Frame width |
| `height` | int | sensor_h / `360` | Frame height |
| `fps` | int | `25` | Frames per second |
| `codec` | string | `h264` | Codec: `h264`, `h265`/`hevc`, `jpeg`/`mjpeg` |
| `profile` | int | `2` | H.264 profile: 0=Baseline, 1=Main, 2=High |
| `bitrate` | int | `3000000` / `1000000` | Target bitrate (bps) |
| `max_bitrate` | int | `0` | Max bitrate; 0=auto (4/3 of target for capped modes) |
| `rc_mode` | string | `cbr` | Rate control: `cbr`, `vbr`, `fixqp`, `smart`, `capped_vbr`, `capped_quality` |
| `gop` | int | same as fps | GOP length (keyframe interval in frames) |
| `init_qp` | int | `-1` | Initial QP (-1=SDK default; required for fixqp, 0-51) |
| `min_qp` | int | `-1` | Minimum QP (-1=SDK default) |
| `max_qp` | int | `-1` | Maximum QP (-1=SDK default) |
| `ip_delta` | int | `-1` | QP delta I vs P frames (T31+, -1=SDK default) |
| `pb_delta` | int | `-1` | QP delta P vs B frames (T31+, -1=SDK default) |
| `max_psnr` | int | `0` | PSNR quality cap for capped modes (T31+) |
| `nr_vbs` | int | `2` | Number of VBs for framesource |
| `ivdc` | bool | `false` | ISP-VPU Direct Connect (T23+, reduces rmem) |
| `osd_enabled` | bool | `true` | Per-stream OSD enable |
| `jpeg` | bool | `true` | Per-stream JPEG snapshot enable |
| `jpeg_quality` | int | global | Override `[jpeg]` quality for this stream |
| `jpeg_fps` | int | global | Override `[jpeg]` fps for this stream |

---

### `[image]`

ISP image tuning for RVD. For multi-sensor, use `[sensor1_image]`.

The image knobs take the camera's own units: 0-255 with 128 neutral on
Ingenic and Novatek, other ranges where a backend publishes them
(`raptorctl rvd get-isp` lists each knob's range under `caps`). A knob may
also be `auto`, which hands it back to the sensor tuning, where the camera
has an auto mode for it (`caps.<knob>.auto`); on Ingenic no knob has one.

At start, rvd sets each knob as follows:

- **Named in the config:** set to its number, or to `auto`. A number
  outside the knob's caps is clamped to them, with a log line naming the
  key and the range. `auto` on a knob without an auto mode, a knob this
  camera cannot set, and a value the HAL refuses are logged with the key,
  and the knob is left as the tuning has it.
- **Left out, and the HAL publishes caps for it:** with an auto mode, left
  with the tuning; without one, set to its published neutral.
- **Left out, and no caps:** set to the default below, as before the caps
  existed.

A value that is neither a number nor `auto` is logged and counts as left
out. `raptorctl config get image` lists a knob the config leaves out with
the value rvd starts it at, or `auto`.

The camera's units apply to `[sensor1_image]` and later sections as well,
but those take numbers only: `auto` and the rule above are `[image]`'s.

On Ingenic the published neutrals are the defaults below, so a camera
starts exactly as it did.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `brightness` | int or `auto` | neutral (`128`) | 0-255 on Ingenic |
| `contrast` | int or `auto` | neutral (`128`) | 0-255 on Ingenic |
| `saturation` | int or `auto` | neutral (`128`) | 0-255 on Ingenic |
| `sharpness` | int or `auto` | neutral (`128`) | 0-255 on Ingenic |
| `hue` | int or `auto` | neutral (`128`) | 0-255 on Ingenic |
| `sinter` | int or `auto` | neutral (`128`) | Spatial noise reduction (0-255, T10-T31) |
| `temper` | int or `auto` | neutral (`128`) | Temporal noise reduction (0-255, T10-T31) |
| `ae_comp` | int or `auto` | `128` | AE compensation (no caps on Ingenic) |
| `max_again` | int | `160` | Max analog gain (0-160) |
| `max_dgain` | int | `80` | Max digital gain (0-160) |
| `dpc_strength` | int or `auto` | neutral (`128`) | Dead pixel correction (0-255, T23/T31) |
| `drc_strength` | int or `auto` | neutral (`128`) | Dynamic range compression (0-255, T21/T23/T31) |
| `defog_strength` | int or `auto` | neutral (`128`) | Defog/dehaze (0-255, T23/T31) |
| `wdr` | int | (unset) | Wide dynamic range tone mapping on (1) or off (0), Novatek; unset keeps the sensor tuning's. Live: `raptorctl rvd set-wdr` |
| `highlight_depress` | int or `auto` | neutral (`0`) | Highlight depression (0-255, T10-T31) |
| `backlight_comp` | int or `auto` | neutral (`0`) | Backlight compensation (0-10, T23/T31) |
| `hflip` | int | `0` | Horizontal flip (0 or 1) |
| `vflip` | int | `0` | Vertical flip (0 or 1) |

Which knobs each Ingenic SoC has, and their published caps:
[12-hal-caps.md](12-hal-caps.md#6-isp-knob-caps).

A day/night switch (`set-running-mode`, normally from RIC) makes the
vendor driver reload the tuning bin's block for the new mode, dropping
runtime settings (T41/T32: anti-flicker; T31: max gains, backlight
comp, highlight depress). raptor-hal records every tuning value set
through it and replays them after the switch, so the values above (and
`[sensor] antiflicker`) hold in both modes, as at boot.

T32/T33 switch to night only when the sensor's `-night.bin` sits next
to the day bin in `/etc/sensor`. Without it the ISP stays in day,
`set-running-mode` answers an error, and RIC logs it.

---

### `[jpeg]`

JPEG snapshot channel configuration for RVD. Controls the paired
JPEG encoder channels that provide snapshots and MJPEG feeds.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable JPEG snapshot channels |
| `quality` | int | `75` | JPEG quality (1-100) |
| `fps` | int | `1` | JPEG capture FPS |
| `bufshare` | bool | `false` | Share encoder buffers (incompatible with refmode) |
| `idle` | bool | `true` | Stop JPEG encoder when no viewers (saves CPU/VPU) |

Per-stream overrides: set `jpeg`, `jpeg_quality`, `jpeg_fps` in
`[streamN]` sections.

`fps` is enforced by the encoder rate controller on T31 and newer.
The older SDK generation (T20/T21/T23/T30) has no JPEG rate control
(its divider only processes H.264/H.265), so there the HAL enforces
the configured fps in `get_frame`, dropping early frames before they
are copied out. A snapshot taken while the channel is already
streaming can wait up to one fps interval for the next delivered
frame; on-demand snapshots are unaffected (fresh demand resets the
pacing).

On T20/T21/T30 a continuously receiving JPEG channel additionally
costs the H.264 streams ~25% encoder throughput (fixed per-frame
scheduling on the shared VPU; T23 and newer parts are unaffected),
so on those SoCs RVD duty-cycles the channel: it receives only
around each configured frame and stops in between, keeping the main
streams at full rate while an MJPEG viewer is attached (measured on
T21: 18.3 → 24.0 of 25 fps). `idle = true` still stops the encoder
entirely when nobody is watching.

---

### `[ring]`

Ring buffer sizing for RVD. Ring buffers are the IPC transport
between RVD (producer) and all consumer daemons (RSD, RHD, RWD, etc).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `refmode` | bool | `false` | Zero-copy mode: encoder writes directly to SHM, ring carries metadata only |
| `main_slots` | int | `32` | Main stream ring slot count |
| `main_data_mb` | int | `0` | Main ring data MB; 0=auto-size from bitrate |
| `sub_slots` | int | `32` | Sub stream ring slot count |
| `sub_data_mb` | int | `0` | Sub ring data MB; 0=auto-size from bitrate |

---

### `[audio]`

Audio input/output configuration for RAD.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable audio daemon |
| `input` | string | `amic` | Input type: `amic` (analog mic), `dmic` (digital mic array) |
| `sample_rate` | int | `16000` | Sample rate (Hz) |
| `codec` | string | `l16` | Codec: `pcmu`, `pcma`, `l16`, `aac`, `opus` |
| `bitrate` | int | `128000` (aac) / `32000` (opus) | Encoder bitrate (bps) |
| `opus_complexity` | int | `5` | Opus complexity (0-10, lower=less CPU) |
| `volume` | int | `80` | Mic input volume |
| `gain` | int | `25` | Mic input gain |
| `device` | int | `1` | Audio input device number |

**Digital mic (input=dmic, T30/T31/T32/T33/T40/T41):**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `dmic_count` | int | `1` | Number of digital mics (1/2/4) |
| `dmic_aec_id` | int | `0` | Which mic for AEC processing (0-3) |

**Audio output (speaker/backchannel):**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `ao_enabled` | bool | `false` | Enable speaker output |
| `ao_volume` | int | `80` | Speaker volume |
| `ao_gain` | int | `25` | Speaker gain |
| `ao_sample_rate` | int | same as input | Speaker sample rate |

**Audio effects (requires libaudioProcess.so):**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `aec_enabled` | bool | `false` | Acoustic echo cancellation (requires ao_enabled) |
| `aec_profile_path` | string | `/etc` | Directory containing webrtc_profile.ini |
| `ns_enabled` | bool | `false` | Noise suppression |
| `ns_level` | int | `1` | NS level: 0=low, 1=moderate, 2=high, 3=veryhigh |
| `hpf_enabled` | bool | `false` | High-pass filter (removes DC offset/low rumble) |
| `agc_enabled` | bool | `false` | Automatic gain control |
| `agc_target_dbfs` | int | `10` | AGC target level (0-31 dBfs) |
| `agc_compression_db` | int | `0` | AGC compression gain (0-90 dB) |

---

### `[audio2]`, `[audio3]`

Optional extra encoder outputs on the same capture. Each section feeds
the PCM RAD captures for `[audio]` to its own encoder and publishes it to
a ring of the same name (`audio2`, `audio3`), so a consumer that needs
another codec or bitrate (Opus for a live view next to AAC-LC for
recording) reads it pre-encoded instead of transcoding on the camera.
Sample rate, input and effects are shared with `[audio]`. Nothing
happens unless a section sets `codec`.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `codec` | string | `none` | `none`, `pcmu`, `pcma`, `l16`, `aac`, `opus` (`pcmu`/`pcma` only when `[audio] sample_rate` is 8000) |
| `bitrate` | int | codec default | Encoder bitrate for `aac`/`opus` (bps), read from this section, not `[audio]` |
| `aac_profile` | string | as `[audio]` | AAC profile |
| `opus_complexity` | int | as `[audio]` | Opus complexity |
| `on_demand` | bool | `true` | Encode only while a consumer holds the ring (`rss_ring_acquire`); `false` encodes continuously |

On-demand outputs restart from a fresh codec state on resume and dead
readers are reaped every 10 s, so a consumer **must** `rss_ring_acquire`
the ring or it never receives a frame (see the ring consumer guide).
A failed extra output never stops `audio`. They follow `ai-disable` /
`ai-enable` and `audio-restart`, and `status` / `config-show` list them as
`"outputs":[{ring,codec,on_demand,running}]`.

Memory: each extra ring is created with 32 slots and 128 KB of data
(256 KB for `l16`), on top of the `audio` ring.

---

### `[rtsp]`

RTSP streaming server configuration. Shared by both RSD (compy-based)
and RSD-555 (live555-based). Both backends read from this section.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable RTSP server |
| `port` | int | `554` (plain) / `322` (TLS) | RTSP listen port |
| `max_clients` | int | `8` | Max simultaneous clients (compile max 8) |
| `username` | string | (empty) | Digest auth username (both required to enable) |
| `password` | string | (empty) | Digest auth password |
| `tls` | bool | `false` | Enable RTSPS (port defaults to 322). With an unusable cert/key RSD refuses to start rather than serve plaintext |
| `tls_cert` | string | `/etc/ssl/certs/uhttpd.crt` | TLS certificate path |
| `tls_key` | string | `/etc/ssl/private/uhttpd.key` | TLS private key path |
| `tls_cipher_preference` | string | `default` | `default` or `chacha20` (see below) |
| `session_name` | string | `Raptor Live` | SDP session name (s=) |
| `session_info` | string | (empty) | SDP session description (i=) |
| `session_timeout` | int | `60` | Session timeout in seconds (min 10) |
| `send_timeout` | int | `10` | Seconds a write to a client may take before the client is disconnected (1-300); a TCP player that stops reading is cut instead of holding its slot |
| `preauth_timeout` | int | `10` | Seconds a new connection may go without one accepted request (credentials included) before it is dropped; when every slot is taken the oldest such connection makes way for a new one (1-300) |
| `tcp_sndbuf` | int | `65536` | TCP send buffer bytes (lower=less latency) |
| `rtcp_sr` | bool | `true` | Send RTCP Sender Reports every 5s, first ~1s after PLAY (RSD only). NVRs (ffmpeg/Frigate/go2rtc) use the SR NTP<->RTP mapping for A/V sync; disabling it lets audio/video drift apart in long recordings |
| `backchannel` | bool | `false` | Two-way audio (ONVIF Profile T). Offers PCMU, PCMA, opus, AAC and L16 on one sendonly section; the client picks by sending, TCP interleaved or UDP. Decoded client audio lands in the `speaker` ring; rsd answers with RTCP receiver reports |
| `backchannel_codecs` | string | `` (all) | Restrict the offer, e.g. `pcmu,opus`. Clamped to what the build carries; a disabled codec's packets are dropped like a never-offered payload type. Read per session, so `raptorctl rsd set-backchannel-codecs <list>` applies without a restart (`""` = all). Excluding PCMU (the ONVIF baseline) is honored but warned. `raptorctl rsd status` names the effective offer; `clients` names each session's active codec |
| `jpeg` | bool | `false` | Serve the JPEG rings over RTSP at `/jpeg` and `/jpeg_sub` (RFC 2435 MJPEG, RSD only). RVD encodes JPEG on demand, so frames flow only while a consumer holds the ring |
| `out_buffer_size` | int | `-1` (auto) | live555 sink staging buffer (RSD-555 only). live555 silently truncates any access unit larger than this — every oversized keyframe loses its bottom rows — so the default sizes video sinks from that ring's frame bound (the encoder's stream buffer) and audio sinks small; an explicit value pins one size for every sink and warns when it sits below the bound |
| `sei_timecode` | bool | `true` (sample conf ships `false`) | Send a MISB ST 0604 UTC timecode SEI with every video frame (RSD only; ~36 bytes/frame, spliced before the first VCL NAL; survives client-side `-c copy` recording) |

A DESCRIBE for a video stream whose parameter sets (SPS/PPS/VPS) the
reader has not cached yet, as right after rvd or rsd restarts, is parked
for up to 2 s while the reader asks the encoder for an IDR, then answered
with whatever is cached (`no parameter sets` is logged). Other clients,
new connections and the control socket are served meanwhile: the wait
does not hold rsd's event loop. Only an authenticated client can start
the wait.

**Endpoint aliases:**

Custom URL aliases replace the default `/streamN` paths for each
stream. Only the alias is accepted when set -- the default path is
disabled, in DESCRIBE, SETUP and PLAY alike (SETUP and PLAY resolve the
stream from the URI without its track control, e.g. `trackID=0`). Aliases must match `[A-Za-z0-9_.-]+` and cannot shadow
reserved names (`main`, `sub`, `audio`, `backchannel`).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `endpoint_main` | string | (empty) | Sensor 0 main (replaces /stream0) |
| `endpoint_sub` | string | (empty) | Sensor 0 sub (replaces /stream1) |
| `endpoint_s1_main` | string | (empty) | Sensor 1 main (replaces /stream2) |
| `endpoint_s1_sub` | string | (empty) | Sensor 1 sub (replaces /stream3) |
| `endpoint_s2_main` | string | (empty) | Sensor 2 main (replaces /stream4) |
| `endpoint_s2_sub` | string | (empty) | Sensor 2 sub (replaces /stream5) |

**RSD-555 overrides (`[rtsp-555]`):**

RSD-555 reads all config from `[rtsp]` but checks `[rtsp-555]` first
for `port`, allowing both backends to run on different ports
simultaneously.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `port` | int | falls back to `[rtsp]` port | RSD-555 listen port |

**TLS cipher preference:**
- `default` -- mbedtls built-in order (GCM-first in TLS 1.3). Best
  on hardware with AES acceleration.
- `chacha20` -- force ChaCha20-Poly1305 only for TLS 1.3; TLS 1.2
  falls back to CBC/CCM/GCM. Best on Ingenic MIPS where scalar
  ChaCha20 beats the /dev/aes hardware engine.

---

### `[http]`

HTTP server for snapshots and MJPEG streaming (RHD).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable HTTP server |
| `port` | int | `8080` | HTTP listen port |
| `max_clients` | int | `8` | Max simultaneous clients (compile max 8). A connection that sends no request within 5 s is closed; when all are taken, the oldest such one (at least 1 s old) makes room for a new connection |
| `username` | string | (empty) | Basic auth username (both required to enable) |
| `password` | string | (empty) | Basic auth password |
| `https` | bool | `false` | Enable HTTPS |
| `cert` | string | `/etc/ssl/certs/uhttpd.crt` | TLS certificate path |
| `key` | string | `/etc/ssl/private/uhttpd.key` | TLS private key path |
| `exif_timestamp` | bool | `true` (sample conf ships `false`) | Embed the frame capture time (UTC, µs; ring UTC mapping with wall-clock fallback) as EXIF `DateTimeOriginal`/`SubSecTimeOriginal` in `/snap.jpg` and every MJPEG frame |
| `sign_snapshots` | bool | `true` (sample conf ships `false`) | Append an Ed25519 signature (APP15 segment before EOI, covers the whole image incl. EXIF) to `/snap.jpg` using the device key from `[recording] sign_key`; verify with `rverify snapshot.jpg -k <pubkey>` |

---

### `[osd]`

OSD global settings for ROD.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable OSD system |
| `isp_osd` | bool | `false` | Use ISP OSD instead of IPU OSD (T23/T32/T40/T41) |
| `font` | string | `/usr/share/fonts/default.ttf` | Font file path |
| `font_size` | int | `24` | Default font size |
| `font_color` | string | `0xFFFFFFFF` | Default text color (BGRA hex) |
| `font_stroke` | int | `1` | Default stroke width (0-5) |
| `stroke_color` | string | `0xFF000000` | Default stroke color (BGRA hex) |
| `time_format` | string | `%Y-%m-%d %H:%M:%S` | strftime format for `%time%`. `%f` expands to 2-digit frame number (00-N based on stream0 fps) |
| `privacy_color` | string | `0xFF000000` | Privacy cover fill color (BGRA) |

ISP OSD works with IVDC and has zero DDR bandwidth overhead. IPU OSD
is the default and works on all platforms.

---

### `[osd.<name>]`

Individual OSD elements. Each `[osd.<name>]` section defines one
element. Elements can also be added/removed at runtime via raptorctl.

**Common keys:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `type` | string | `text` | Element type: `text`, `image`, `overlay`, `receipt` |
| `position` | string | `top_left` | `top_left`, `top_center`, `top_right`, `bottom_left`, `bottom_center`, `bottom_right`, `center`, or `x,y` |
| `visible` | bool | `true` | Element visibility |
| `sub_only` | bool | `false` | Render on sub-stream only |

**Text element keys:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `template` | string | (empty) | Text with `%time%`, `%uptime%`, `%hostname%` expansion |
| `align` | string | (empty) | Text alignment: `left`, `center`, `right` |
| `font_size` | int | `0` | Font size (0=use global) |
| `max_chars` | int | `20` | SHM width sizing (max 128) |
| `update` | string | `tick` | Update mode: `tick` (every second), `change` (on content change) |
| `color` | string | (null) | Text color (BGRA hex, null=use global) |
| `stroke_color` | string | (null) | Stroke color (BGRA hex, null=use global) |
| `stroke_size` | int | `-1` | Stroke size (-1=use global) |

**Image element keys:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `path` | string | (empty) | Path to raw BGRA image file |
| `width` | int | `0` | Image width in pixels |
| `height` | int | `0` | Image height in pixels |

**Receipt element keys:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `max_lines` | int | `20` | Max visible lines |
| `max_line_length` | int | `80` | Max characters per line |
| `timeout` | int | `0` | Byte accumulation timeout (seconds) |
| `bg_color` | string | `0x80000000` | Background color (BGRA) |
| `source` | string | (empty) | Input source: `fifo` or `uart` |
| `device` | string | (empty) | FIFO or UART device path |

---

### `[ircut]`

IR-cut filter and day/night control for RIC.

Everything in this section except the wiring is live: thresholds, the
trigger choice, the bank policies, timings and `night_fps` all change at
runtime through `raptorctl ric set-threshold` / `set-trigger`, apply
immediately with defined mid-regime semantics, and persist with
`config save`. Only `gpio_*`, `adc_channel` and `enabled` are read once
at startup — re-pinning a live ircut coil is a hardware hazard, not a
tuning knob. The PWM keys (`pwm_*`) and `ir_levels` are read at startup
too; `ir_step_gain` is live.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable IR-cut control |
| `mode` | string | `auto` | Operating mode: `auto`, `day`, `night` |
| `trigger` | string | `luma` | Trigger source: `luma`, `gain`, `adc`, `photo` |
| `hysteresis_sec` | int | `5` | Consecutive seconds before switching |
| `poll_interval_ms` | int | `1000` (luma/gain/adc) / `100` (photo) | Polling interval |
| `gpio_ircut` | int | `-1` | IR-cut GPIO (-1=auto from /etc/thingino.json) |
| `gpio_ircut2` | int | `-1` | Second IR-cut GPIO |
| `ircut_dev` | string | (unset) | IR-cut behind a motor driver's character device instead of pins, e.g. `/dev/gc6153_ir_cut`: ric writes `1` for day (filter in) and `0` for night. Unset = auto: `"ircut": 999` in `/etc/thingino.json` tries `/dev/tmi8152_ir_cut`, then `/dev/gc6153_ir_cut`, and keeps looking at each actuation until the driver's node appears (logged once, `IR-cut device appeared`). The GPIO keys and `pulse_ms` do not apply |
| `gpio_irled` | int | `-1` | 850nm IR LED GPIO (-1=auto from /etc/thingino.json) |
| `gpio_irled2` | int | `-1` | 940nm IR LED GPIO (-1=auto from /etc/thingino.json) |
| `gpio_ircut_active_low` | bool | `false` | Single-pin ircut is driven inverted (a dual-pin pair expresses polarity by pin order instead: first = day, second = night) |
| `gpio_irled_active_low` | bool | `false` | 850 bank lights on 0. The `_active_low` flags pair with pins configured manually here; a pin discovered from thingino.json (including its `{pin, active_low}` object form) carries its own polarity and overrides them |
| `gpio_irled2_active_low` | bool | `false` | 940 bank lights on 0 |
| `pwm_irled` | int | `-1` | 850nm bank on a PWM output instead of a pin: the channel on `pwmchip0` (no other chip can be named). `-1` = auto from `/etc/thingino.json` (a `gpio.ir850` object with a `pwm_channel` and no pin). Set together with `gpio_irled`, the channel is driven and the pin left alone (warned). `gpio_irled_active_low` does not apply: polarity is the pwmchip's own |
| `pwm_irled2` | int | `-1` | 940nm bank PWM channel, same rules |
| `pwm_irled_level` | int | `100` | 850 duty when lit, % of the period (1-100, clamped). Unset = `pwm_level` from `/etc/thingino.json`, else 100; an explicit value wins over the JSON |
| `pwm_irled2_level` | int | `100` | 940 duty when lit, same rules |
| `pwm_period_ns` | int | `50000` | PWM period of both banks in ns (100-1000000000, clamped). 20 kHz: a night exposure spans hundreds of periods so the picture does not band, and the switching is above hearing |
| `ir_levels` | list | (empty) | PWM 850 bank only: IR brightness steps in % of the period, ascending, at most 8 (e.g. `10,20,40,70,100`); an entry out of 1-100 or not above the one before is dropped with a warning, and parsing stops at an entry it cannot read. Every night starts on the first step and climbs one while the IR-lit gain stays above `ir_step_gain` for `hysteresis_sec` polls, never down within a night; each climb re-arms the cooldown so the night baseline is sampled on the step the night settles on. Empty = the one level `pwm_irled_level`, which is also what a manual `ir850 on` always lights at |
| `ir_step_gain` | int | `16000` | Total gain above which the ladder climbs to the next step (>= 0). Live via `raptorctl ric set-threshold ir_step_gain <n>` |
| `ir850` | bool | `true` | Enable 850nm IR LED (visible glow, stronger illumination) |
| `ir940` | bool | `false` | Enable 940nm IR LED (invisible, weaker illumination). Auto-enabled after pin discovery when 940 is the board's only bank and no `ir940` key is set; an explicit `false` wins |
| `pulse_ms` | int | `100` | Dual-GPIO ircut coil pulse width in ms (1-1000). 10ms moved some filters intermittently; 100ms measures reliable, and board metadata (thingino.json delay_us) or an explicit setting still wins |
| `night_fps` | int | `0` | Night sensor rate (0 = off). Entering night drops the sensor to this rate via rvd's transient `set-sensor-fps` (encoder rate control and GOP follow, IDR spacing holds in seconds); day restores the boot rate. Frame period bounds integration time, so a lower rate lets AE trade gain (noise) for photons. The luma trigger's baselines are sampled inside the night regime and stay valid; with `trigger = gain`, calibrate `day_threshold` with this enabled |

**Luma trigger (default):**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `night_luma` | int | `20` | AE luma below this triggers night (0-255) |
| `night_gain` | int | `80000` | Total gain above this triggers night |
| `day_gain_pct` | int | `25` | Night-to-day: gain below this % of night baseline |
| `probe_gain_pct` | int | `90` | Night: gain dip below this % of the night baseline lifts the IR LEDs for an ambient luma probe (0 = off) |
| `probe_holdoff_sec` | int | `60` | Minimum seconds between failed probes |
| `probe_recheck_sec` | int | `0` | Probe anyway after this long in night with no dip (0 = off). Cuts the IR, so it visibly disturbs live video |
| `probe_blind_sec` | int | `300` | The same, but only while the night baseline sits at the AE floor (gain 1x, or EV 1), where no dip can ever show daylight; `probe_recheck_sec` wins when set (0 = never) |
| `probe_reject_sec` | int | `7200` | After a probe's day fails, a later probe switches only on a room clearly brighter than that probe read, for this long at most; a reading at the AE floor is not kept (0 = keep none). See 26-ric-daynight-design.md, "A probe's day that failed" |

AE luma comes from `GetAeLuma` on T23/T31, from the 256-bin AE
histogram on Gen3, and from the 5-bin AE histogram (bin-midpoint
weighted mean) on T10/T20/T21/T30, whose SDKs have no `GetAeLuma`.
All sources land on the same 0-255 scale, so `night_luma` means the
same thing on every platform.

The probe covers sensors whose gain range compresses under IR
(measured on T20: gain ceiling 8192, night baseline 1299 with IR
lit, lights-on 1024 -- the 25% day ratio can never fire). A dip
below `probe_gain_pct` of the baseline lifts the IR LEDs, AE
settles, and the now-trustworthy luma decides day. A truly dark
night sits at its baseline and never probes; a probe that finds
darkness restores the LEDs and holds off. Boards with no enabled IR
bank skip the probe entirely and ride luma directly back to day.

Strong close-range IR can wash the scene so thoroughly that room
light barely moves any AE metric (a Wyze V3 a hand-span from the
wall reads lit at 91% of its dark EV -- inside any dip threshold's
noise band). The interval recheck covers that: after
`probe_recheck_sec` in night with no dip, the probe runs anyway, so
dawn latency is bounded by the interval on wash-dominated scenes at
the cost of a brief IR blink per interval. It is off by default; the
narrower `probe_blind_sec` covers the case that otherwise never ends:
IR washing a lit scene down to the AE floor, where the dip threshold
is below anything AE can report. The probe dip itself
watches EV where the platform reports it, because AE can answer new
light with exposure time alone while gain sits at its floor.

**Gain trigger (legacy):**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `night_threshold` | int | `40000` | Total gain above this triggers night |
| `day_threshold` | int | `25000` | Total gain below this triggers day |

**ADC trigger (photoresistor):**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `adc_channel` | int | `0` | ADC channel |
| `adc_night` | int | `200` | ADC below this triggers night |
| `adc_day` | int | `600` | ADC above this triggers day |

**Photo trigger (EV + AWB, `trigger=photo`):**

```
EV:  0 (bright) ────────────────────────────── 400K (dark)
         │              │                  │
     ev_day=5000   ev_night=50000   ev_deep=150000
     ← day detect   night detect →   forced night →
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `photo_ev_night` | int | `50000` | EV above this is dark |
| `photo_ev_deep` | int | `150000` | EV above this is very dark (fixed-EV fallback) |
| `photo_ev_day` | int | `5000` | EV below this is bright (starts day detection) |
| `photo_rgain_rec` | int | `0` | R-gain AWB baseline (0=auto-calibrate from 16 bright samples) |
| `photo_bgain_rec` | int | `0` | B-gain AWB baseline (0=auto-calibrate from 16 bright samples) |

The EV thresholds are absolute, per-sensor values; the defaults were
tuned on a gc2053 (T31). EV scales differ wildly between SoC
generations -- a T20 reads ~1.3M lit and ~50M dark where a T31 reads
~2-20K for the same scenes -- so every `photo_ev_*` value must be
re-derived from `raptorctl ric status` readings on the actual camera.

Two invariants both matter when scaling: `photo_ev_day` must sit
ABOVE the lit-scene EV (or AWB calibration never samples and the WB
detection paths stay armed on the fixed-EV fallback alone), and it
must sit BELOW the EV of the IR-lit night scene (or the day detector
reads the camera's own IR as "bright"). On short-throw scenes with
strong IR -- a T20 in a small room measures IR-lit night at 370K
against 1.3M lit-day -- those two requirements contradict and the
photo trigger cannot be tuned to work; use the default luma trigger
there. The stock algorithm this trigger descends from avoided the
problem by PWM-dimming the IR emitter into a fixed EV band, which is
not implemented here.

A camera that boots in darkness enters night on EV evidence alone
(about three seconds at the default poll — the stock algorithm's
behavior) and runs without WB detection until the first day period
calibrates; calibration only samples in day mode, and only from a
scene whose EV stands still, so the baseline can never learn
IR-shifted or mid-transition values.

---

### `[recording]`

Media recording to SD card for RMR.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable recording |
| `mode` | string | `continuous` | Mode: `continuous`, `motion`, `both` |
| `stream` | int | `0` | Stream index (0=main, 1=sub, 2-5 for multi-sensor); used when `streams` is unset |
| `streams` | string | unset | Record several video rings at once, comma-separated ring names with an optional file tag: `main, s1_main:R` records the front camera and an RCD rear camera together. At most 3. The first stream is untagged and keeps the plain file names; every other one writes the same names plus `_<tag>` (`16-59-00_R.mp4`), in segments and clips; without a tag it takes the ring name up to the first `_` (`s1_main` -> `s1`). Tags are letters, digits, `_` and `-`. Bad or duplicate entries are skipped with a warning. Unset = `stream` alone, exactly as before |
| `audio` | bool | `true` | Include audio |
| `segment_minutes` | int | `5` | Segment rotation interval (minutes). Segments open on wall-clock boundaries (the :00 the OSD shows): the first after start is short, an IDR is requested at the first frame past each boundary so the split lands within a frame (a pre-boundary request restarts the GOP and lands the key early, offsetting every split by a constant GOP phase), and a 5s floor guards backward clock steps |
| `segment_seconds` | int | `0` | Nonzero overrides `segment_minutes` with a seconds-granularity interval (debugging and test harnesses) |
| `storage_path` | string | auto | Recording path. Unset: `<mount>/raptor` on the largest mounted card partition (`/dev/mmcblk*` under `/mnt`), re-checked while unusable so a card mounted late is found; no card falls back to `/mnt/mmcblk0p1/raptor`. `raptorctl rmr status` reports the path in use. Auto-created when it resolves to mounted media (SD/NFS/SMB — any filesystem other than `/`); never auto-created on the root filesystem, so an absent SD card cannot spill recordings onto flash. While no destination is writable RMR stands by detached from the rings (logging `waiting for storage` once a minute) so an absent card costs the encoder nothing, then reattaches and starts recording as soon as the media appears (hot-plug) |
| `max_storage_mb` | int | `0` | Max storage (MB); 0=unlimited. Covers every stream's files: cleanup deletes the oldest segments first, a file together with its tagged siblings (`X.mp4` + `X_R.mp4`), never a file RMR has open (so a stepping clock cannot stall it), on a background thread 15 s after rotation with 0.5 s between files. Only names RMR gives its files are counted or deleted: `YYYY-MM-DD` day folders (and `HH` hour folders) holding `HH-MM-SS[_tag][.N].mp4`; anything else under the storage path, such as a card's other folders when `storage_path` is the card root, is left alone |
| `min_free_mb` | int | `0` | Loop recording: delete the oldest segments (as `max_storage_mb`) to keep this much free on the medium; 0=off. With either limit set, a full card makes room instead of stopping the recording. Dashcam images default to 1024 |
| `hour_dirs` | bool | `true` | Segments go to `<storage_path>/YYYY-MM-DD/HH/HH-MM-SS[_tag].mp4` (a name already taken in that second gets `.1` to `.9` before `.mp4`); false keeps a day in one `YYYY-MM-DD/` directory. Cleanup reads both layouts. Clips and timelapse stay per day |
| `prebuffer_sec` | int | `5` | Pre-event footage buffer (0-5 seconds) |
| `prebuffer_max_mb` | int | `10` | Ceiling (1-64 MB) for each stream's video pre-buffer. The buffer is sized from the stream's observed byte rate (`(prebuffer_sec + 1) x bytes/s x 1.25`, at least 1 MB) and only grows to this; lower it on small boards, at the cost of a shorter pre-roll for streams above it. Not allocated in `continuous` mode |
| `clip_length_sec` | int | `60` | Motion clip max duration before rotation |
| `clip_max_mb` | int | `100` | Max total clip storage (MB); with `clip_max_pct` set and this unset, the share alone applies |
| `clip_max_pct` | int | `0` | Clips' share of the card in %; with `clip_max_mb` also set, the smaller wins (0 = off) |
| `lock_max_pct` | int | `15` | Locked recordings' share of the card in % (`<root>/locked`, never reached by loop deletion of the main tree) |
| `lock_max_mb` | int | `0` | Locked recordings' quota in MB; set, it replaces `lock_max_pct` |
| `lock_after_sec` | int | `0` | A lock (`raptorctl rmr lock`, an impact) also covers segments opened this long after it |
| `sei_timecode` | bool | `true` (sample conf ships `false`) | Embed a MISB ST 0604 UTC timecode SEI in every recorded frame (H.264/H.265; skipped for MJPEG or when the ring has no UTC mapping) |
| `sign` | bool | `true` (sample conf ships `false`) | Sign recordings with an Ed25519 hash chain (uuid boxes; verify with `rverify`) |
| `sign_key` | string | `/etc/raptor/sign_ed25519.key` | Signing key seed. Generated on first use; public key exported to `<sign_key>.pub` |
| `direct_io` | bool | `false` | Write segments and clips with `O_DIRECT`: the card is fed by DMA and the page cache stays free of the recording. A filesystem that refuses it is written buffered; `rmr status` counts the files written direct in `io_direct_files` |
| `sync_interval_ms` | int | `10000` | `fdatasync` the open segment and clip (with their GPS index) this often; a power cut loses at most about this much, and a pulled or failing card is noticed within it (a `write()` to a card that went away still succeeds into the page cache; only a sync reports it). `0` syncs only at close. Measured on a T31X at 1080p30, 3 Mbit/s: no dropped frames and no extra backlog, iowait 0.09% -> 0.49%. The NT98529 dashcam config sets `1000` |
| `write_buffer_kb` | int | `1024` | Recording I/O runs on a writer thread behind this much buffer (256-65536), so a stalled card or share delays writes instead of dropping frames. Held for rmr's lifetime; the NT98529 dashcam config sets `4096` for front + rear |
| `gps` | bool | `true` | Embed RTD's `telematics` records (GPS, g-sensor) as indexed dashcam GPS boxes, readable by `exiftool -ee` and GPX converters; `rverify -g` lists them with their signature verdict. A segment or clip gets the GPS box only when RTD's ring is attached as it opens, so without RTD recordings are unchanged |

**Provenance signing:** every segment and clip carries a chain of
164-byte `uuid` signature boxes: a genesis box over the init segment
(`ftyp+moov`), one box after each fragment group covering all bytes
since the previous box, and a flagged final box over the `mfra` tail
proving clean close. Each box signs `SHA-512(span) || prev_signature`
with the device key, so any edit, removal, or reordering breaks the
chain, and files cut by power loss verify up to the last complete
box. Players skip the boxes. Verify with
`rverify -k <pubkey> file.mp4`; export the key with
`raptorctl rmr export-pubkey`.

---

### `[timelapse]`

Timelapse capture for RMR: keyframes sampled from the recording
stream at an interval and written as an ordinary all-intra MP4 whose
timestamps run at `playback_fps`, so real time is compressed by
`interval x playback_fps` (10s x 30 = 300x) and the file plays
everywhere with no post-processing. Files land under
`<storage_path>/timelapse/` with the same date-directory layout,
SEI timecodes (each frame carries its true capture UTC), and
Ed25519 signature chain as every other recording -- `rverify`
works unchanged. RMR runs when either `[recording]` or this section
is enabled; with `[recording] enabled = false` only the timelapse
writes.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable timelapse capture |
| `interval` | int | `10` | Seconds between frames (clamped to >= 2) |
| `playback_fps` | int | `30` | Timestamp rate written to the file (1-120). Changing it live rotates the file: a track's timeline cannot bend mid-file |
| `file_frames` | int | `0` | `0` = rotate daily at local midnight; `N` = rotate every N frames (clamped to >= 60), letting a file span midnight |
| `max_mb` | int | `2048` | Quota for the timelapse directory, enforced separately from `max_storage_mb`; 0 = unlimited |

Runtime control (persisted by `config save` after any change):
`raptorctl rmr timelapse-status`, `timelapse-enable`,
`timelapse-disable` (closes the file), `timelapse-set
interval|playback_fps <n>`, and `timelapse-snap` to capture one
sample immediately. A tick requests an IDR from the encoder so the
sample lands within a frame; below the GOP length the sampler
degenerates to taking every natural keyframe. After a stall the
sampler takes one frame and reschedules -- a timelapse never
back-fills a burst for time that produced nothing.

---

### `[telematics]`

GPS receiver and g-sensor for RTD (dashcams). The hardware comes from
`/etc/thingino.json`, not from here:

```json
"gps": { "uart": "/dev/ttyS1", "baud": 9600 },
"gsensor": { "model": "da221", "i2c": 2, "addr": 39 }
```

RTD exits when neither is present. The g-sensor needs the kernel's
i2c-dev (`/dev/i2c-*`).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Start RTD (it still exits without hardware) |
| `gps_device` | string | -- | Overrides `gps.uart` |
| `gps_replay` | string | -- | Replay an NMEA log, one epoch per second, looping, instead of the receiver |
| `speed_unit` | string | `kmh` | `%unit%` and `%speed%` in `kmh` (Km/h) or `mph`; `raptorctl rtd set-speed-unit` changes it live |
| `osd` | bool | `true` | Feed ROD template variables |
| `set_clock` | bool | `true` | Set the system clock and the RTC from GPS when they are more than 2 s off (fix with 4+ satellites; never from `gps_replay`). A dashcam usually has no network for NTP |
| `accel_hz` | int | `50` | G-sensor sample rate (1-400) |
| `impact_g` | float | `1.5` | Deviation from the resting vector that counts as an impact; `0` disables |
| `impact_clip` | bool | `true` | An impact starts an RMR event clip (`[recording] mode = both` or `motion`) and shows `%event%` |
| `impact_clip_sec` | int | `30` | How long the clip is held after the last impact |
| `impact_lock` | bool | `true` | An impact locks the current and previous segment, as `raptorctl rmr lock` does (`[recording] lock_*`) |

**OSD variables** (for `[osd.<name>] template`): `%speed%` (unpadded),
`%unit%`, `%lat%` (`N:34.051`), `%lon%` (`W:118.235`), `%alt%`,
`%heading%`, `%sats%`, `%gps%` (`GPS`, `NO FIX`, `NO GPS`), `%gx%`
`%gy%` `%gz%` `%g%` (acceleration, g), `%event%` (`SOS` while an
impact clip is held). The stock dashcam overlay is one element:

```ini
[osd]
time_format = %Y/%m/%d %H:%M:%S

[osd.dashcam]
type = text
template = %time%   %lat%  %lon%  %speed%%unit%
position = bottom_left
max_chars = 52
```


### `[cameras]` and `[camera1]`..`[camera4]`

External cameras (RCD), each published as an extra sensor in slot 1 or 2
(`sN_main` / `sN_sub`). See [31 - External Cameras](31-external-cameras.md).

`[cameras]`:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Start RCD |
| `iface` | string | -- | Camera link; empty leaves networking alone |
| `local_ip` | string | `192.168.0.3` | Our address on the link (EthCam modules expect .3) |
| `netmask` | string | `255.255.255.0` | |
| `dhcp` | bool | `true` | DHCP server on `iface`, static lease per camera `mac` |
| `dhcp_start` / `dhcp_end` | string | `192.168.0.12` / `.20` | Pool for unknown clients |
| `power_gpio` | int | `-1` | Camera supply switch (USB529Pro 860 rear connector: 116) |
| `power_cycle` | bool | `true` | Power-cycle the cameras when RCD starts |

`[cameraN]`:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | |
| `type` | string | `ethcam` | Driver: `ethcam` (Novatek EthCam rear module) |
| `ip` | string | -- | Camera address; with `mac` also its DHCP lease |
| `mac` | string | -- | `aa:bb:cc:dd:ee:ff`; EthCam MACs come from the chip ID |
| `slot` | int | N | Sensor slot 1 or 2; one camera per slot |
| `codec` | string | `h264` | `h264` or `h265` |
| `sub` | bool | `true` | Also the display stream (`sN_sub`) |
| `main_data_mb` / `sub_data_mb` | int | `3` / `1` | Ring data sizes |

---

### `[motion]`

Motion detection for RMD (state machine) and RVD (IVS pipeline).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable motion detection |
| `algorithm` | string | `move` | Algorithm: `move`, `base_move`, `persondet`, `yolo` |
| `sensitivity` | int | `3` | Sensitivity: move 0-4, persondet 0-5 |
| `grid` | string | `4x4` | Move only: auto-generate ROI grid |
| `cooldown_sec` | int | `10` | Cooldown after motion stops |
| `poll_interval_ms` | int | `500` | Motion polling interval |
| `skip_frames` | int | `5` | Process every Nth frame in IVS |
| `record` | bool | `true` | Trigger recording on motion |
| `record_post_sec` | int | `30` | Continue recording after motion stops |
| `gpio_pin` | int | `-1` | GPIO to assert on motion |

**Explicit ROIs (disables grid):**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `roi_count` | int | `0` | Number of ROI zones |
| `roi0`...`roiN` | string | -- | ROI coordinates: `x0,y0,x1,y1` |

**Persondet options:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `det_distance` | int | `2` | Detection distance: 0=6m, 1=8m, 2=10m, 3=11m, 4=13m |
| `motion_trigger` | bool | `false` | Require motion before running deep learning |

**YOLO options:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `model` | string | `/usr/share/models/magik_model_yolov5.bin` | Model path. A JZDL model, or an `.ogx` one where raptor-hal is built with `OGX=1` (T31) |
| `num_classes` | int | `4` | Number of classes (must match model) |
| `conf_threshold` | int | `40` | Confidence threshold (0-100%) |
| `nms_threshold` | int | `50` | NMS threshold (0-100%) |
| `detect_interval_ms` | int | `0` | Least time between the starts of two inferences on the standalone (JZDL) inference thread; frames that arrive sooner are released untouched, so the next inference runs on a fresh frame. `0` = every frame (a negative value is taken as 0). Lower it to cap the CPU that detection takes |

---

### `[track]`

PTZ tracking in RMD: while `[motion]` is active with `algorithm = yolo`,
the head is moved toward a detection through motors-daemon. One move at
a time; boxes are read once the head has stopped. Off by default.
A value outside its range is held to it with a warning.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable tracking |
| `shadow` | bool | `false` | Log the moves without sending them |
| `classes` | string | (empty) | Class ids to follow, e.g. `0` or `0,2`; empty = any |
| `min_confidence` | int | `40` | Least confidence of a followed box (0-100%) |
| `deadzone_pct` | int | `15` | No pan while the aim point is this close to the centre (0-100) |
| `deadzone_y_pct` | int | `deadzone_pct` | No tilt while it is this close (0-100) |
| `aim_y_pct` | int | `50` | Aim point down the box, % of its height (0-100) |
| `steps_x_per_frame` | int | `0` | Pan steps that move the view one frame width (0 = no pan, max 10000) |
| `steps_y_per_frame` | int | `0` | Tilt steps that move the view one frame height (0 = no tilt, max 10000) |
| `gain_pct` | int | `80` | Share of the error corrected by one move (0-100) |
| `max_steps_x` | int | `0` | Largest single pan move (0-10000); `0` = the range motors-daemon reports, else 10000. A smaller reported range caps it too; the range is asked once motors-daemon answers and retried every 5 s while it does not |
| `max_steps_y` | int | `0` | Same for tilt |
| `settle_ms` | int | `1000` | Ignore results stamped sooner than this after the head stops, including after it returns home (0-60000) |
| `average` | int | `1` | Results since the last stop averaged into one move (1-32) |
| `speed` | int | `0` | Motor speed, `0` = the head's own |
| `lost_sec` | int | `5` | Forget the target after this long unseen (0-86400) |
| `home_on_idle` | bool | `true` | Go back when motion ends; a re-trigger waits for the head to stop before it tracks again |
| `invert_x` | bool | `false` | Invert the pan direction |
| `invert_y` | bool | `false` | Invert the tilt direction |
| `motors_socket` | string | `/dev/md` | motors-daemon's socket |

---

### `[webrtc]`

WebRTC streaming server for RWD. Provides WHIP signaling for
browser-based live viewing.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable WebRTC daemon |
| `udp_port` | int | `8443` | UDP port for ICE/DTLS/SRTP |
| `http_port` | int | `8554` | HTTP port for WHIP signaling |
| `max_clients` | int | `2` | Max simultaneous WebRTC peers |
| `cert` | string | (empty, required) | TLS/DTLS certificate path |
| `key` | string | (empty, required) | TLS/DTLS private key path |
| `https` | bool | `true` | HTTPS for signaling (enables Talk button) |
| `local_ip` | string | auto-detected | Local IP for ICE candidates |
| `audio_mode` | string | `auto` | `auto` (passthrough when possible) or `opus` (always transcode) |
| `opus_complexity` | int | `2` | Opus transcode complexity (0-10) |
| `opus_bitrate` | int | `64000` | Opus transcode bitrate (bps) |
| `username` | string | (empty) | HTTP Basic auth username (both required to enable) |
| `password` | string | (empty) | HTTP Basic auth password |

---

### `[webtorrent]`

WebTorrent P2P sharing for RWD. Enables remote NAT traversal via
a WebSocket tracker.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable WebTorrent sharing |
| `tracker` | string | `wss://tracker.openwebtorrent.com` | WebSocket tracker URL |
| `stun_server` | string | `stun.l.google.com` | STUN server hostname |
| `stun_port` | int | `19302` | STUN server port |
| `tls_verify` | bool | `true` | Verify tracker TLS cert |
| `viewer_url` | string | `https://viewer.thingino.com/share.html` | Viewer page URL |
| `share_key` | string | auto-generated | Fixed share key (min 8 chars) |

---

### `[webcam]`

USB webcam gadget for RWC. Exposes the camera as a UVC+UAC USB
device.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable webcam daemon |
| `device` | string | `/dev/video0` | UVC gadget device |
| `jpeg_stream` | string | `jpeg0` | Ring for MJPEG 1080p |
| `h264_stream` | string | `main` | Ring for H.264 1080p |
| `jpeg_sub_stream` | string | `jpeg1` | Ring for MJPEG 360p |
| `h264_sub_stream` | string | `sub` | Ring for H.264 360p |
| `buffers` | int | `4` | V4L2 buffer count (2-8) |
| `audio` | bool | `true` | Enable USB microphone |
| `audio_stream` | string | `audio` | Audio ring name (requires codec=l16) |

---

### `[push]`

Stream push to an external receiver for RSP. RTMP/RTMPS pushes to
streaming services (YouTube, Twitch, custom endpoints); a
`udp://host:port` URL instead sends raw RTP datagrams with no
session or handshake, for relays and custom receivers on the local
network. UDP push is video only and never queues: a send the socket
refuses is dropped, so the receiver always gets the freshest frame.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable stream push |
| `url` | string | (empty, required) | `rtmp://`, `rtmps://`, or `udp://host:port` (brackets for IPv6 literals) |
| `stream` | int | `0` | Stream index: 0=main, 1=sub |
| `audio` | bool | `true` | Include audio (RTMP only; transcoded to AAC if needed) |
| `autostart` | bool | `true` | Start pushing on daemon launch |
| `reconnect_ms` | int | `5000` | Reconnect delay on failure (1000-60000) |
| `tcp_sndbuf` | int | `262144` | TCP send buffer bytes (RTMP only) |

A UDP receiver needs the codec out of band (raw RTP carries no
signaling). ffplay: a four-line SDP (`m=video PORT RTP/AVP 96`,
`a=rtpmap:96 H264/90000`, or `H265`) with
`-protocol_whitelist file,udp,rtp`. gstreamer: `udpsrc port=PORT
caps="application/x-rtp,media=video,encoding-name=H264,payload=96,clock-rate=90000"
! rtph264depay ! ...` (`H265`/`rtph265depay` for HEVC). set-url may
change host and port at runtime but not the scheme.

---

### `[srt]`

SRT listener for RSR. Serves MPEG-TS over SRT protocol.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `false` | Enable SRT listener |
| `port` | int | `9000` | SRT listener port (UDP) |
| `latency` | int | `120` | SRT latency in ms (TsbPd buffer) |
| `passphrase` | string | (empty) | AES encryption passphrase (empty = no encryption) |
| `pbkeylen` | int | `16` | AES key length: 16 (AES-128), 24 (AES-192), or 32 (AES-256) |
| `max_clients` | int | `4` | Max simultaneous SRT clients (1-8) |
| `stream` | int | `0` | Default video stream: 0=main, 1=sub |
| `audio` | bool | `true` | Include audio in TS stream |

Clients can override the default stream by setting SRT STREAMID to
a ring name (`main`, `sub`, `s1_main`, `s1_sub`, `s2_main`, `s2_sub`).

Example: `ffplay srt://camera-ip:9000` for main stream,
`ffplay "srt://camera-ip:9000?streamid=sub"` for sub stream.

---

### `[filesource]`

File source for RFS. Replaces RVD+RAD on platforms without ISP
hardware (A1). Plays video/audio files into ring buffers.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable file source |
| `video_file` | string | (empty) | Video file path (H.264/H.265 raw or MP4) |
| `audio_file` | string | (empty) | Audio file path (raw PCM) |
| `codec` | string | `auto` | Video codec: `auto`, `h264`, `h265` |
| `fps` | int | `25` | Playback frame rate |
| `loop` | bool | `true` | Loop playback |
| `audio_codec` | string | `l16` | Audio codec: `l16`, `pcmu`/`g711u`, `pcma`/`g711a`, `aac`, `opus` |
| `audio_sample_rate` | int | `16000` | Audio sample rate |
| `video_ring_name` | string | `main` | Video ring buffer name |
| `video_slots` | int | `32` | Video ring slot count |
| `video_data_mb` | int | `2` | Video ring data size (MB) |
| `audio_ring_name` | string | `audio` | Audio ring buffer name |
| `audio_slots` | int | `32` | Audio ring slot count |
| `audio_data_mb` | int | `1` | Audio ring data size (MB) |

---

### `[log]`

Logging configuration. Shared by all daemons.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `level` | string | `info` | Log level: `fatal`, `error`, `warn`, `info`, `debug`, `trace` |
| `target` | string | `syslog` | Log target: `syslog`, `stderr`, `file` |
| `file` | string | (empty) | Log file path (when target=`file`) |

Command-line flags override: `-d` sets level to `trace`, `-f` sets
target to `stderr`.

---

### Per-Daemon Sections: `[rvd]`, `[rsd]`, `[rsd-555]`, `[rad]`, `[rod]`, `[rhd]`, `[rwd]`, `[rwc]`, `[rmr]`, `[rmd]`, `[rtd]`, `[rfs]`, `[rsp]`, `[ric]`

CPU affinity and real-time scheduling. Only meaningful on dual-core
SoCs (T40, T41, A1).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `cpu_affinity` | int | `-1` (no pin) | Pin to CPU core (0 or 1) |
| `sched_priority` | int | `-1` (SCHED_OTHER) | SCHED_FIFO real-time priority (1-99) |

---

## 5. CLI Tools

These programs use no config file.

**raptorctl** -- CLI control tool. Communicates with daemons via Unix
sockets at `/var/run/rss/<daemon>.sock`.

| Flag | Description |
|------|-------------|
| `-h` | Show help |
| `-v` | Show version |
| `-j '<json>'` | Send raw JSON to a daemon |

**ringdump** -- Ring buffer inspection tool.

| Flag | Description |
|------|-------------|
| `-f` | Follow (continuous output) |
| `-d` | Dump raw frame data |
| `-l` | Show frame latency |
| `-n <count>` | Limit number of frames |
| `-v` | Show version |
| `-h` | Show help |

**rac** -- Audio playback and recording tool.

| Subcommand | Description |
|------------|-------------|
| `record [-d <seconds>]` | Record audio from device |
| `play [-r <rate>]` | Play audio to speaker |
| `status` | Show audio pipeline status |
| `ao-volume <value>` | Set speaker volume |
| `ao-gain <value>` | Set speaker gain |

---

## 6. Key Paths

| Path | Purpose |
|------|---------|
| `/etc/raptor.conf` | Default config file |
| `/var/run/rss/` | Runtime directory |
| `/var/run/rss/<daemon>.pid` | PID files |
| `/var/run/rss/<daemon>.sock` | Control sockets |
| `/dev/shm/` | Ring buffers and OSD shared memory |
| `/etc/thingino.json` | Auto-discovered GPIO pins (IR-cut, LEDs) |
| `/proc/jz/sensor/` | Procfs sensor auto-detection |

---

## 7. Runtime Configuration

Most config values can be changed at runtime without restarting
daemons. Use raptorctl to modify values and `config-save` to persist:

```sh
# Change a value at runtime
raptorctl rvd enc-set 0 bitrate 2000000

# Read current config
raptorctl rvd config-get-section stream0

# Persist to disk
raptorctl rvd config-save
```

ISP image tuning, encoder parameters (via `enc-set`/`enc-get`), OSD
elements, audio volume/gain, and motion sensitivity are all
hot-configurable. Structural changes (adding streams, changing codec
type, enabling/disabling daemons) require a daemon restart.
