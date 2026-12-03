# iris: VP9 and AV1 decoding hangs after a seek

Found and fixed on the OnePlus Pad 3 (`erhai`, SM8750, iris gen2 firmware) on 2026-12-03. The fix is the upstream
series "media: iris: Fix issues exposed during decoder seek" (v2, Vishnu Reddy, 2026-11-10, lore
`20261110-fix_dec_seek-v2`), patches 1/3 and 3/3. Commits in this tree: `750ec3405` (3/3) and `e737e19d9` (1/3,
applied by hand: the property table differs here). Patch 2/3 (tier) is not needed: this tree already picks the tier
control per codec.

## What happened

A seek in any V4L2 stateful client (FFmpeg `vp9_v4l2m2m`/`av1_v4l2m2m`, GStreamer `v4l2vp9dec`/`v4l2av1dec`,
Firefox/Zen through the system FFmpeg) is `STREAMOFF`/`STREAMON` on the OUTPUT (bitstream) queue. After it H.264 and
HEVC go on; VP9 and AV1 deliver no more frames.

The path, from `dev_dbg` of every HFI packet and the `v4l2_qbuf`/`v4l2_dqbuf` tracepoints:

1. Input `STREAMON` calls `iris_set_properties()`, and `iris_hfi_gen2_session_set_config_params()` sends the bitstream
   configuration of the input port again, although it was already set at the first `STREAMON`.
2. The firmware treats it as a new sequence and raises an input port settings change (`HFI_CMD_SETTINGS_CHANGE` on
   port 1); the driver enters `IRIS_INST_SUB_DRC | IRIS_INST_SUB_INPUT_PAUSE`.
3. For H.264 the firmware also sends the output port settings change and a capture buffer flagged `PSC_LAST`, the
   driver signals the source change, the client restarts capture, and decoding resumes. For VP9 and AV1 it sends
   nothing more: the session stays paused (`sub_state` `0x22`) until the client gives up.

Patch 1/3 skips the input port configuration once the settings change properties are set (they are reset only when
the session opens), so a seek no longer triggers the settings change. Patch 3/3 uses the output buffer count the
firmware reports for VP9 and AV1 instead of capping it at 4; without it the decoder can run short of capture buffers
in split mode.

## Checks (2026-12-03, `qcom-iris.ko` of this branch on the running `fr2` kernel)

- `tools/tab/iris-seek-fix-check.sh` in the workspace: H.264, HEVC, VP9 and AV1 through `*_v4l2m2m` are bit-exact
  with the software decoders for the whole clip, after a seek in mid-stream, after a seek from the end of the stream
  and after seeks to 0.2 to 0.5 s before the end; GStreamer `v4l2*dec` delivers frames after a seek for all four.
- YouTube 1080p60 VP9 (itag 303) and AV1 (itag 399) in Zen through the system FFmpeg: five seeks forward and back,
  the picture continues after each.
- Before the fix the same checks hang for VP9 and AV1 (FFmpeg, GStreamer, Zen) and pass for H.264 and HEVC.
