# HUD Tour

Five tabs. Every control maps to a specific Lua line, listed in [docs/GUI_TERMINOLOGY.md](https://github.com/ITakeCake/BrakeTestGUI/blob/master/docs/GUI_TERMINOLOGY.md) in the repo.

The window is aspect locked to 3.4260:1 via `preserveAspectRatio` in `app.json`, so it resizes freely but never reaches a shape the layout was not designed for. Type and spacing scale with the window using CSS container queries. See [docs/UI_SIZING.md](https://github.com/ITakeCake/BrakeTestGUI/blob/master/docs/UI_SIZING.md) for the traps involved.

## Main

![Main tab](https://github.com/ITakeCake/BrakeTestGUI/raw/master/docs/images/ui_main.png)

Stopping distance is [true path](Measurement-Details#chord-vs-true-path), with average wheel angle beside it and the 8 config slots underneath. The deceleration curve is drawn behind the average G number from the run's real 2 kHz samples.

The coloured square at the top right of Speed gates shows detector state, and is also a switch.

| square | meaning |
|---|---|
| grey | detector off, nothing will be recorded |
| orange | armed, waiting for a stop |
| yellow, pulsing | recording now |
| green | run just finished |

Clicking it toggles the detector. Clicking it mid run aborts that run.

## Config

![Config tab](https://github.com/ITakeCake/BrakeTestGUI/raw/master/docs/images/ui_config.png)

What this test is. Saved into one of 8 slots.

`Steer at` selects which speed trips the scripted steering. `Record`, `Brake`, or a `Custom` mph. Binding it to Record or Brake keeps the trigger correct when you later edit those numbers. A hand typed figure goes stale silently.

## Settings

![Settings tab](https://github.com/ITakeCake/BrakeTestGUI/raw/master/docs/images/ui_settings.png)

How the app behaves. Global, never saved into a slot.

HUD opacity drives one `--bt-a` CSS custom property, so backgrounds, borders, shadows and accent fills all fade together. At 0 percent only text remains.

## Details

![Details tab](https://github.com/ITakeCake/BrakeTestGUI/raw/master/docs/images/ui_details.png)

Chord vs. true path, the steering breakdown, and a per wheel brake torque grid with real sparklines from the run.

![Details brake torque](https://github.com/ITakeCake/BrakeTestGUI/raw/master/docs/images/ui_details_torque.png)

## History

![History tab](https://github.com/ITakeCake/BrakeTestGUI/raw/master/docs/images/ui_history.png)

Read from the actual `BrakeTestResults_Straight.csv`, not a cache, so it always agrees with the file you would open in Excel. Best run means shortest distance, not most recent. The header is frozen.

`Open file location` reveals the CSV in your file browser. `Trim history` writes a timestamped `.BAK_` copy before truncating, so a mis click is recoverable.
