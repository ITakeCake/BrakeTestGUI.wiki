# Measurement Details

## The three speed gates

```
Brake at + Coast margin   accelerate to here, then lift
Brake at                  full brake applied here
Record from               measurement window OPENS here
...
|v| <= 1.0 m/s            measurement window CLOSES here
```

`Record from` must be at or below `Brake at`, the UI clamps it. Set them equal to start measuring the instant the brake goes down. Set `Record from` lower and the car is already braking when the clock starts, which measures a stop "from 60" without including the pedal application transient.

`Coast margin` is overshoot. The auto driver accelerates past `Brake at` by this much, then lifts and coasts back down, so the brake lands on a settled chassis instead of mid throttle.

## Two ways to trigger a run

**Passive detector.** Arms whenever brake input exceeds 0.05 while airspeed is at or near `Record from`. Drive and brake normally and it records. This is the default path and needs nothing switched on.

**Auto driver** (Settings tab). Accelerates, holds, coasts, brakes and stops on its own. Scripted steering only exists in this path, because a scripted steer input during a hand driven run would fight your own input. The UI disables it with the auto driver.

## The measurement state machine

`brakeState` runs `idle -> waiting -> measuring -> idle`, evaluated every physics step.

1. **idle to waiting.** The detector arms.
2. **waiting to measuring.** Airspeed crosses below `Record from`. Position and the true airspeed at that instant are captured. The true value is logged as `actual_start_mph` and shown as `Actual`, the speed you really started from rather than the one you asked for.
3. **measuring.** Each step accumulates true path distance and samples deceleration.
4. **measuring to idle.** Airspeed reaches `|v| <= 1.0 m/s`, the same cutoff stock `wheels.lua` uses. Results are computed, pushed to the HUD, and appended to the CSV.

## How stopping distance is calculated

Position is sampled when the measurement window opens and again when it closes. Distance and average G come from those two points plus the accumulated path. No per frame accumulation, no self computed physics. Same underlying method as stock `wheels.lua`, but sampled on the physics thread. See [The Stock Speed Sampling Bug](Stock-Speed-Sampling-Bug) for why that distinction matters.

## Chord vs. true path

Two numbers answering different questions.

- **True path** (`arc_dist_m`): accumulated per step distance actually travelled. Shown on Main.
- **Chord** (`dist_m`): straight line between start and stop points. Shown on Details.

They agree on a straight stop. Under steering the chord is shorter, and the pair is what makes a steering brake test interpretable.
