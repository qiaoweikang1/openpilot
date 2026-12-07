# Tesla cooperative-steering local patch

`opendbc_repo` is a third-party submodule (`onemiless/opendbc`), so the
cooperative-steering fixes we need cannot be pushed as commits. They live here
as a patch that is applied on top of the pinned submodule commit.

## Apply

```bash
cd /data/openpilot
git -C opendbc_repo checkout 270e1a55
git -C opendbc_repo apply tools/tesla_coop/coop_steering.patch
PATH=/usr/local/venv/bin:$PATH scons -j4   # only needed if C++ changed; this patch is Python-only
```

## What it changes

File: `opendbc/sunnypilot/car/tesla/coop_steering.py`

- **debug capture** gated by the `/data/coop_debug` sentinel file, CSV written to
  `/data/coop_debug.csv` (columns: `t, vEgo, steerAngle, steerTorque,
  angle_override, apply_in, apply_out, lat_active, dev`).
- **engage soft start**: on engagement the controller starts from the current
  wheel angle and ramps the command at most 60 deg/s instead of jumping to the
  planner target (observed 17 deg step at engage before).
- **override limits**: contribution clamped to +-3 deg, slew capped at 60 deg/s,
  decayed at 10 deg/s when the driver brakes or the wheel is fought away.
- **intent from deviation, not torque**: the driver's intent is taken from how
  far the wheel deviates from the commanded angle (>1.5 deg deadzone, 60 % gain)
  instead of from `steeringTorque`. On this platform the Tesla EPS reports its
  own self-steer torque on that signal, and the old torque-based logic turned
  that into a positive feedback loop: the car steered itself left/right with
  hands off the wheel.

## Why opendbc is pinned to `270e1a55`

`a19917773333-stack/opendbc` (`slgame-tesla`, e.g. `60da7f3e`) requires 3-bit
`DAS_steeringControl` firmware (`0x489` / `0x054` present). Cars still on the
2-bit firmware are forced into `dashcamOnly` and openpilot will not control.
`270e1a55` (onemiless/opendbc, dev-sp) supports both encodings.
