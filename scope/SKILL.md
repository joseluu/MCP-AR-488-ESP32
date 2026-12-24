---
name: scope
description: Drive the Tektronix TDS784A oscilloscope through the AR-488-ESP32 GPIB gateway via the `tek-tds784a` MCP server. Use when the user mentions TDS784, oscilloscope, scope measurements, waveform capture, or screen hardcopy.
---

# scope — TDS784A control via MCP

The `tek-tds784a` MCP server exposes 29 tools across 7 groups. SI units everywhere (V, s, Hz, Ω). All write tools drain `*ESR?`+`ALLEv?` and surface any non-zero result in `errors_after`.

## Tool surface (Phase 1)

**Plumbing**: `raw_scpi`, `verify_instrument_identity`, `get_errors`, `wait_operation_complete`.

**Setup state**: `get_setup_state`, `set_setup_state(confirm=…)`, `save_internal(slot)`, `recall_internal(slot)`, `factory_reset(confirm=…)`. Slots are 1..10.

**Acquisition**: `autoset`, `set_acquisition_mode(SAMPLE|PEAKDETECT|HIRES|ENVELOPE|AVERAGE)`, `set_average_count(2..10000)`, `set_acquisition_state(RUN|STOP)`, `arm_single_and_wait(timeout_s)`.

**V / H / Trigger**: `set_vertical(ch, …)`, `set_horizontal(scale_s, position_pct, record_length)`, `set_trigger_edge(source, level_v, slope, coupling, holdoff_s, mode)`, `get_acquisition_setup(channels=…)`.

**Measurements**: `measure(ch, kind, source2)`, `measure_snapshot(ch)`, `set_measurement_ref_levels(method, high, mid, low, mid2, units)`, `measure_with_acq_stats`, `measure_with_polled_stats`.

**Waveform**: `get_waveform(channels, start_idx, end_idx, width=2)` — atomic single-shot multi-channel (ARMS a new acquisition). `read_frozen_waveform(channels, …)` — non-destructive read of the CURRENT record (defaults to full record length; writes CSV to `~/scope_captures/`, returns path + per-channel summaries; inlines arrays only ≤1000 pts). `arm_single()` / `check_triggered()` — non-blocking arm + poll pair for event-detection loops where actions must be interleaved while the scope waits.

**Screen**: `get_screen(layout, palette)` — returns inline PNG + JSON metadata.

## Acquisition model — READ THIS before setting timebase/record length

The TDS784A stores a fixed **50 points per division**, and records longer
than 500 points span MORE than the 10 visible screen divisions (the Record
Length menu literally reads "5000 points in 100divs", "15000 points in
300divs", "50000 points in 1000divs"). Consequences:

- **Sample interval = (s/div) / 50.** NOT `(10 × s/div) / record_length` —
  that naive formula is wrong by ×10 at 5000 pts, ×30 at 15000 pts.
- To hit a target resolution, set the timebase: `s/div = 50 × dt_wanted`.
  E.g. 40 ns/sample (25 MS/s) → 2 µs/div. Record length then only extends
  the captured DURATION: 15000 pts × 40 ns = 600 µs.
- With Fit to Screen OFF, the screen shows 500 points (10 div × 50); the
  rest of the record is off-screen (zoom or GPIB readout only). Don't judge
  a capture by the screen — read the record. (With Fit to Screen ON, see
  below.)
- Acquisition mode (SAMPLE vs HIRES) does NOT change this rate rule; both
  follow (s/div)/50 at these settings. Use SAMPLE for logic/UART decoding.
- Always confirm the ACTUAL interval from the returned preamble (`XINCR`)
  or `time_s` — never assume it from the settings you sent.
- `HORIZONTAL:TRIGGER:POSITION <pct>` positions the trigger within the FULL
  record (`PT_OFF` in the preamble), not within the screen.

### Fit to Screen (`HORIZONTAL:FITTOSCREEN 1|0`) — check it first

Query `HORIZONTAL:FITTOSCREEN?` before interpreting the screen. When ON, the
whole record is compressed into the 10 visible divisions, so the screen
label and the SCPI scale disagree (verified 2026-10-05):

- `HORIZONTAL:MAIN:SCALE?` returns the ACQUISITION scale; the
  `dt = (s/div)/50` rule still applies to that value (e.g. 100 ns ->
  XINCR 2 ns).
- The screen footer (`M ...`) shows the DISPLAYED scale =
  record_length × dt / 10 (2500 pts × 2 ns / 10 = 500 ns/div), and the
  screen shows the entire record instead of the first 500 points.
- So with Fit to Screen ON, a screenshot spans record_length × dt, not
  10 × (SCPI scale). Never derive timings from the footer label without
  knowing this flag; use XINCR from the preamble.
- Changing record length with Fit to Screen ON changes the displayed
  time/div while the SCPI scale stays fixed.

### Frozen capture: the current settings may not be the capture's

The rule `dt = (s/div)/50` only holds if the timebase has not been changed
since the acquisition. On a STOPPED record, `HORIZONTAL:MAIN:SCALE?`, the
screen's sample rate and the footer (`M ...`) can all describe the current
knob setting instead of the record. Seen 2026-12-24 (Fit to Screen ON, Zoom
ON): SCPI scale 200 us/div, screen "250kS/s" and "M 400us", but the record
had been taken at 2 ms/div with 40 us/sample, so every on-screen time was
10x too short. Likely cause (inferred, not observed): the main timebase was
changed after the acquisition.

- Trust only the waveform preamble: `WFMPRE:CHn:XINCR?` (sample interval)
  and `WFMPRE:CHn:WFID?` (V/div, s/div and record length of the record).
- Compare WFID's s/div with `HORIZONTAL:MAIN:SCALE?`. If they differ, the
  settings were changed after the capture: ignore all screen timings.
- This mismatch is NOT the Fit to Screen effect: Fit to Screen changes the
  displayed scale, but SCPI scale / 50 should still equal XINCR.
- Zoom is NOT the cause and needs no reset before a capture (verified
  2026-12-24): with `ZOOM:STATE ON`, changing the zoom only moves
  `ZOOM:HORIZONTAL:SCALE?` (0.5 -> 0.2); `HORIZONTAL:MAIN:SCALE?`, WFID and
  XINCR stay the same, and so does the decoded data.
- Zoom does change the footer (2 ms/div at 0.5X reads "M 4.00ms") and only
  part of the record may be visible. Decode the full record, not the screen.
- The zoom factor is relative to 50 points/div, not to the full record:
  points on screen = 500 / factor. For a 2500-point record, 0.2X shows all
  of it and "0.5X" shows only 1000 points (a 2.5x magnification).
- Cross-check against a duration known from the signal itself (bit time,
  protocol leader) before naming a protocol or a baud rate.

## Gotchas found in use (2026-10-05)

- **Never call scope tools in parallel.** Concurrent calls interleave on the
  single GPIB link: errors 410/420 (Query INTERRUPTED/UNTERMINATED), then
  `get_screen` fails ("cannot identify image file") and acquisitions hang.
  One call at a time; `get_errors` to drain afterwards.
- **`get_waveform(width=2)` can return garbage**: flat traces equal to the
  position offset, raw values 0..255 alternating (looks like bytes parsed
  one per sample) while the scope reports `DATA:WIDTH 2`. `width=1` worked
  on the same setup. Check that raw values span more than one byte before
  trusting a width=2 capture; 8-bit is enough for logic signals.
- **Unrecognized x10 probes**: `CHn:PROBE` is read-only (error 100) and
  `CHn:PROBEFUNC:EXTATTEN` doesn't exist on v4.1e (error 113). Leave the
  channel at x1, set scale/10 (0.2 V/div = 2 V/div real) and multiply
  readings by 10. Recognized Tek x10 probes report a gain of 0.1.
- **Logic signals that look centered on 0 V** (e.g. a 3.3 V clock reading
  -1.2..+1.8 V) mean the probe ground clips aren't on the DUT ground: the
  scope only sees capacitive coupling. Fix grounds before judging levels
  or shapes.
- Automatic FREQ/PERIOD give absurd values (e.g. 236 MHz on a 6 MHz clock)
  when ringing/notches cross the mid level; `BANDWIDTH TWENTY` helps, but
  analysing a width=1 capture is more reliable.

## Reading waveforms without destroying a frozen acquisition

`get_waveform` ARMS A NEW single-sequence acquisition — it discards whatever
is currently frozen on screen. For non-destructive readout of an already
captured record, use **`read_frozen_waveform(channels=[...])`**: reads
DATA/CURVE only, defaults to the FULL record (queries RECORDLENGTH — no
window-mismatch 531 errors), saves a CSV (`time_s`, `voltage_v_chN`, raw +
metadata) to `~/scope_captures/` and returns its path plus per-channel
summaries; sample arrays are inlined only for small windows (≤1000 pts), so
big records never blow the tool-output size limit. If the acquisition is
still RUNNING, channels are read sequentially (different trigger events) —
STOP first when cross-channel consistency matters.

Fallback / shell alternative (same plumbing, e.g. for scripted experiments):

    <AR-488-ESP32>/.venv/Scripts/python.exe \
      <AR-488-ESP32>/host_software/request_gpib.py <ip> \
      --waveform --source CH1,CH2 --points 15000 --width 2 --name mylabel

Avoid `raw_scpi("CURVE?")` for bulk reads: ASCII replies get truncated by
the MCP transport on long records.

Before converting samples to time, check that the timebase was not changed
after the capture (see "Frozen capture" above): use `XINCR`, not the screen.

## Event-detection loops (waiting for a rare trigger)

Use the non-blocking pair instead of the blocking `arm_single_and_wait`
when you must interleave other actions (e.g. commanding the device under
test) while the scope waits:

1. `arm_single()` — STOPAFTER SEQUENCE + STATE RUN, returns immediately.
2. …do other things (change DUT state, wait)…
3. `check_triggered()` — poll; `triggered: true` means the sequence
   completed and the record is frozen.
4. `read_frozen_waveform(...)` to fetch it without re-arming.

## SCPI gotchas (v4.1e firmware via AR-488 gateway)

- **SCPI chaining (`;` / `;:`) works for SHORT compounds only.** The arming
  pair `ACQUIRE:STOPAFTER SEQUENCE;:ACQUIRE:STATE RUN` is proven reliable,
  but a long chain (~250 chars, full pulse-trigger setup) fails with header
  error 110 ("unexpected header termination"). Suspected cause: the AR-488
  gateway's input-buffer limit (~128 chars historically), NOT a scope
  limitation — IEEE-488.2 chaining is standard and the scope accepts it.
  Untested consequence: `set_setup_state` replays multi-KB SET? strings in
  one write and may hit the same wall. Until the limit is bench-tested
  (binary-search the failing length; or raise the gateway firmware buffer),
  keep chains under ~100 chars or send one command per call.
- **`SELECT:CHn ON` before reading a channel** — waveform reads of a
  non-displayed channel fail ("capture failed for CHn", error 2241).
- **Trigger coupling DC, not AC, for slow-moving sources** (e.g. an LDR):
  AC coupling boosts fast edges and false-triggers on HF ripple.
- "Data stop > record length" (531) means the requested DATA:START/STOP
  window exceeds the current record — match it to record_length.
- Pulse-width trigger recipe (e.g. catch a DMX break = negative pulse
  100–400 µs on D+): send individually `TRIGGER:MAIN:TYPE PULSE`,
  `TRIGGER:MAIN:PULSE:CLASS WIDTH`, `TRIGGER:MAIN:PULSE:SOURCE CHn`,
  `TRIGGER:MAIN:PULSE:WIDTH:POLARITY NEGATIVE`,
  `TRIGGER:MAIN:PULSE:WIDTH:LOWLIMIT 100E-6`,
  `TRIGGER:MAIN:PULSE:WIDTH:HIGHLIMIT 400E-6`,
  `TRIGGER:MAIN:PULSE:WIDTH:WHEN WITHIN`, `TRIGGER:MAIN:LEVEL <v>`.
  Arm with `ACQUIRE:STOPAFTER SEQUENCE;:ACQUIRE:STATE RUN`, poll
  `ACQUIRE:STATE?` (0 = done). Width triggers fire at the END of the
  qualifying pulse — trigger position ≥50% keeps the whole pulse in-record.

## When to use which stats tool

The TDS784A firmware has **no** measurement-statistics SCPI group. Two alternatives, with different semantics:

- `measure_with_acq_stats(mode='AVERAGE', count=N)` — fast. Sets `ACQUIRE:MODE AVERAGE` with N acquisitions and takes one measurement of the smoothed waveform. **Returns a single value (central tendency). Cannot give stddev or distribution.** Right answer for steady signals where you want a noise-free amplitude/frequency reading.
- `measure_with_polled_stats(n=N)` — slow (N round-trips). Loops `arm_single_and_wait` then reads `MEASUREMENT:IMMED:VALUE?` N times in SAMPLE mode. **Aggregates mean/std/min/max/p5/p95 client-side.** Right answer for jitter, drift, distribution questions.

If the user asks for stddev or "how much does it vary?" — use polled stats. If they say "average" or "filter the noise out" — use acq stats.

## Confirm-required tools

These refuse without `confirm=True`:
- `set_setup_state(setup_string, confirm=True)` — pushes a setup string back. Big blind state change.
- `factory_reset(confirm=True)` — wipes ALL NVRAM setups. Most disruptive.

`*RST` is intentionally not exposed: `set_setup_state` covers "restore a known good", `factory_reset` covers the panic button.

## Atomic capture

`get_waveform(channels=[CH1, CH2])` performs one single-sequence acquisition and reads all channels from that record. CH1 and CH2 are guaranteed to share the same trigger event. Don't try to compose this from `arm_single_and_wait` + per-channel reads — between two trigger events the acquisition can roll.

## Escape hatch

`raw_scpi(command, expect_reply=None, binary=False, timeout_ms=None)` — anything not exposed. `expect_reply=None` autodetects from `?`. Pulse / glitch / runt / logic triggers, MATH/FFT, REF slots, persistence, gating: all `raw_scpi` until Phase 2.

## Connection

Server reads env: `AR488_HOST` (required, set in `.mcp.json`), `AR488_ADDR` (default 1), `AR488_TIMEOUT_MS` (default 2000). One persistent WebSocket per server lifetime — if it dies, restart the MCP server. No reconnect.

## Quick recipes

- **Verify scope reachable**: `verify_instrument_identity` — should return `{vendor: TEKTRONIX, model: TDS 784A, …}`.
- **Save context, experiment, restore**:
  1. `state = get_setup_state()`
  2. mess with vertical/horizontal/trigger
  3. `set_setup_state(state.setup_string, confirm=True)`
- **Clean amplitude reading on a steady sine**: `set_acquisition_mode(AVERAGE)`, `set_average_count(64)`, `measure_with_acq_stats(ch, kind='AMPL')`.
- **Period jitter**: `measure_with_polled_stats(ch, kind='PERIOD', n=64)` — read `std`.
- **See the screen**: `get_screen()` — Claude renders the PNG inline.
