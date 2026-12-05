# GPU frequency governor tuning (from linux-perpetua)

Branch `eb/gpu-devfreq`, written 2026-12-05. Tested on the owner's tablet with kernels `gd1`, `vr1` and `vr2`. On by
default (it is code, not a parameter).

## What changes

Taken from Doctor Logix's `denialwm/linux-perpetua` (`perpetua/v7.3`, 2026-12-02):

- `d641a6892` (perpetua `332bf00dd`): `simple_ondemand` aims at 75-80 % busy (`upthreshold` 50 -> 80,
  `downdifferential` 5) and a rise is capped at the proportional rule; at 95 % busy or more it goes straight to the
  top OPP.
- `1705e6676` (`60fd41d81`): the first downstep from an active window goes down one OPP only, against one-window
  frequency dips.
- `e290bc8a6` (`d15a0c34d`): when the governor's rate lands on the current OPP for four windows in a row, try the
  OPP below; if the load crosses `upthreshold` within three windows the rise takes it back, and the next try waits
  twice as long (up to 64 windows).
- perpetua `0e3959ed9` (drop the bus vote after the GMU's) is already in the port (`a6xx_gmu.c`).

## Our fix: the probe keeps the QoS minimum

devfreq applies the QoS minimum and maximum before it calls the driver's `target` (`devfreq.c`), but the calm-GPU
probe computes "the OPP below" from scratch and could go under the minimum. Denial raises the GPU's `min_freq` (a QoS
request) to the top OPP while it animates (`deniald/cpu_scheduling/gpu_floor.rs`); Adreno 830 draws a shell frame far
below `upthreshold`, so 200 ms into an animation the probe would have stepped the clock down from under Denial's
boost. `7e844a507` keeps the probe at or above the QoS minimum and the thermal floor; `863f36adb` does the same when a
lowered ceiling ends the probe (found in review: the clamp ran after that early return).

## What it gives on this tablet

Little that can be measured, and nothing worse. While the shell animates, Denial pins the GPU at 1100 MHz, so the
governor does not run then. With no touch (video, idle) the GPU spent 3-4 % of the time above its 160 MHz minimum
instead of 4-5 % (1080p30 video in Showtime). A clean before/after of power and smoothness against `fr2` was not
possible: the `fr2` baseline ran with an Android app drawing in Droidloom and with the tablet charging at 1.4 A, and
the owner chose not to flash `fr2` back for it ("keep it if it is not worse"). No GPU errors in the kernel log with
`gd1`, `vr1` or `vr2`; the shell's 16 measured animations are as smooth as before (`vr2`, `Documentation/erhai/panel-vrr.md`).
