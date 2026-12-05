# Variable refresh (VRR) on the OnePlus Pad 3 panel: stepped AVR

Branch `eb/vrr`, written 2026-12-05. Tested on the owner's tablet with kernels `vr1` and `vr2` (`eb/gpu-devfreq` +
`eb/vrr`) and Denial `eb/vrr-panel-range`. **On by default** in the distribution: `erhai-denial` sets `vrr=DSI-1`
and `vrr_stepped=DSI-1` in `/etc/denial/outputs.conf.erhai` (owner's decision of 2026-12-05: changes that save power
and keep the shell as smooth are on by default).

## What the hardware does

The CSOT XN242 panel (`panel-novatek-nt36536.c`, video mode, two DSI links, one INTF per half) runs a 3392x2400
120 Hz mode. The stock device tree lists 120, 144, 90, 60, 50, 48 and 30 Hz for it as stretched porches of the same
link timing; at 30 Hz the vertical front porch is 8000 lines = 26 + 3 x 2658, three whole 120 Hz frames (VTOTAL 2658).
That is what the DPU's AVR ("adaptive variable refresh") gives in stepped mode: when no new frame is triggered, the
INTF repeats the current frame whole, so the refresh drops 120 -> 60 -> 40 -> 30 Hz, and a new frame starts on the
next step boundary. Frames therefore stay on the mode's 120 Hz grid: a frame that arrives in time is shown at the
next 8.33 ms edge, exactly as without VRR. No panel command is involved.

Taken from Doctor Logix's `denialwm/linux-perpetua` (`a2d56473d`, `d10dfcd1b`), reworked for the port's driver
stack; the author's 144 Hz, quad-pipe DSC merge and seamless mode-switch work is not taken (the author's kernel gave
no picture on this unit, 2026-11-21).

## The changes

- `dpu_hw_intf.c/.h`: `avr_ctrl(intf, enable, slow_vtotal, step_lines)` and `avr_trigger` (`INTF_AVR_CONTROL`
  0x270, `INTF_AVR_MODE` 0x274 with the step in lines << 16, `INTF_AVR_TRIGGER` 0x278, `INTF_AVR_VTOTAL` 0x27c).
- `dsi_host.c`, `dsi_manager.c`, `dsi.xml`: `AVR_SUPPORT_ENABLE` (bit 29 of `VID_CFG0`) on both bonded links;
  the DSI connector of a video-mode panel gets the `vrr_capable` property.
- `dpu_encoder_phys_vid.c`, `dpu_encoder.c`: while the CRTC's `VRR_ENABLED` is set, the timing engine is set up with
  `slow_vtotal = steps x vtotal` (steps = mode rate / panel minimum, 4 at 120 Hz) and every kickoff writes the
  trigger; DSI's AVR bit goes on before the INTF's and off after it; frame-done and commit-done timeouts use the
  minimum rate. Nothing AVR is written while `VRR_ENABLED` is off: without VRR the kernel behaves as before.
- `dpu_crtc.c` (`dpu_crtc_get_scanout_position`): a line counter past VTOTAL (a stretched porch) reads as the end of
  the porch; otherwise the vblank timestamp taken when the interrupt is switched on after an idle stretch is one
  frame early.
- `panel-novatek-nt36536.c`: `csot_xn242_desc.vrr_min_vfreq = 30` gives the connector `monitor_range` 30..120 and
  `vrr_capable`. No EDID is added: Denial reads colour from EDID, and the panel has none.

## The compositor side

`VRR_ENABLED` is the compositor's choice (Denial: "Adaptive sync" of the output, `vrr=DSI-1` in `outputs.conf`).
Denial assumed continuous VRR (a late frame is shown as soon as it arrives): it stopped rendering ahead and re-sent
the idle frame every 14.7 ms to stay above an assumed 60 Hz floor. On this stepped panel that cost frames: with VRR on,
the notification shade opened at 120 Hz for only 60 % of its frames instead of 97 %. Denial's `vrr_stepped=DSI-1`
(`EvilBorsch/denial` `eb/vrr-panel-range`, `dc0aeae5`) schedules frames as at the fixed rate and sends no idle
repeats; the panel drops to 30 Hz on its own. The same change runs a display at a fixed rate when `vrr=` is set but
the kernel has no `vrr_capable` (older kernels after a rollback).

## Measurements (owner's tablet, 2026-12-05)

On the cable from the PC (500 mA SDP, the battery slightly discharging), system power = USB in - battery charge,
60 s scenes, VRR off and on in one boot (`tools/tab/kernel-scenes-power.sh VRR_AB=1`, 3 rounds, kernel `vr1`,
Denial with `vrr_stepped`):

| Scene | VRR off | VRR on | |
|---|---|---|---|
| idle home screen | 2730 mW | 1805 mW | -34 % |
| shade open/close in a loop | 5342 mW | 4756 mW | -11 % |
| 1080p30 H.264 in Showtime | 3416 mW | 2677 mW | -22 % |

Kernel `vr2` (one round): 2665/2035, 5253/4862, 3392/2702 mW.

Refresh measured from vblank timestamps (`tools/tab/vblank-rate.py`): 120 Hz without VRR; with VRR 30 Hz idle
(98-100 % of vblanks), 120 Hz during a swipe.

Smoothness: 16 shell animations x 3 runs (`tools/tab/eb20-profile.sh`), VRR off, on, on, off in one boot; frames
with new content counted from the trace (`tools/anim-render-rate.py`, a flip after a Flutter raster GPU job), so
VRR's idle repeats do not count. Every animation keeps its share of frames at 120 Hz and its first-frame latency
within the spread of the two VRR-off runs (shade open 97 % both ways, 234 frames per run).

Screen off/on through Denial with VRR on, 15 cycles (`tools/tab/vrr-dpms-cycles.sh`): VRR comes back each time
(30 Hz idle, 120 Hz in motion), no DSI, underrun or timeout message.

## Not yet checked

- The trigger is written to the INTFs of the two halves one after the other; if the writing thread were preempted
  between them, the halves could start a frame one step apart once (a tear across the middle when an animation
  starts from idle). Not seen in the measurements (they cannot see it); to be watched by eye.
- Touch firmware resets (`0xFD`) and the pen were not exercised (virtual input only); sleep/resume cycles with VRR on.
