# The Stock Speed Sampling Bug

Stock BeamNG's `updateBrakingDistance()` in `wheels.lua` runs at a fixed physics rate, which is good, but it reads `electrics.values.airspeed`, and that value is only refreshed once per rendered frame (`electrics.updateGFX`, called from `onGraphicsStep`), not once per physics step.

![Frame-rate-tied speed sampling bug](https://github.com/ITakeCake/BrakeTestGUI/raw/master/docs/images/stock_stopping_distance_fps_bug.png)

Both threshold checks in that function, whether the car has crossed below the target speed and whether it has slowed to a stop, key off that same stale, frame rate tied value. A frame rate drop, alt tabbing being the easy way to trigger it, changes how long the stale value sticks around, which changes where the test actually starts and ends measuring, even though the position sampling and the distance and G math themselves are exact.

In plain terms, if you tie when you read speed to the frame rate, the moment you hit 60 mph is never quite the same moment twice. The game might check in and see 61 mph, then next check sees 59.1 mph, and the test starts probing from 59.1 mph instead of 60 mph, purely because of when it happened to look.

This is also why `abstelemetry.lua` does not reuse this stock method as is. It needed its own poll accumulator mode instead of copying stock's approach verbatim for ML use.

## The fix

BrakeTest GUI reads speed on the vehicle Lua VM at 2 kHz, one sample per physics step, never on the render thread. Frame rate stops being an input to the result. See [Measurement Details](Measurement-Details) for how the corrected measurement works.

Originally filed as [Issue #1](https://github.com/ITakeCake/BrakeTestGUI/issues/1).
