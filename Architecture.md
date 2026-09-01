# Architecture

```
lua/vehicle/extensions/brakeTest.lua     2 kHz state machine. Measures. Owns the truth.
        |  vehicle VM -> GE VM
lua/ge/extensions/brakeTestUI.lua        Bridge. Formats numbers, reads/writes the CSV.
        |  guihooks.trigger
ui/modules/apps/BrakeTest/app.js         Angular controller. Zero calculations.
ui/modules/apps/BrakeTest/app.html       Template and styling.
```

Two invariants hold this together.

1. **Every display number is a pre formatted string pushed from Lua.** The UI does no arithmetic on results. If a number is wrong, exactly one file is responsible.
2. **`pushAllParams()` is the only UI to Lua path for parameters.** Apply, Start, preset load and vehicle switch all funnel through it, so they cannot disagree.

## Traps when editing the Lua

- **`onPhysicsStep` is near LuaJIT's 60 upvalue per function cap.** New state goes into an existing table (`EXT`, `LT`), never a new local. One more upvalue breaks the file at load with a non obvious error.
- **Relative Lua paths resolve to the userpath's `current/` folder.** Absolute paths fail silently, nothing written, no error.
- **Presets persist twice**, `localStorage` for instant reads, plus a file via Lua so they survive a cache clear.

## Files

| path | role |
|---|---|
| `lua/vehicle/extensions/brakeTest.lua` | vehicle side measurement and recording, 2 kHz |
| `lua/ge/extensions/brakeTestUI.lua` | GE side bridge, CSV read/write |
| `lua/ge/extensions/absCmdChannel.lua` | command channel for the automation and telemetry side |
| `ui/modules/apps/BrakeTest/` | the in game Angular HUD app |
| `tools/sizing-harness.html` | render and measure the HUD outside the game |
| `docs/` | terminology contract, UI sizing traps, brake input proof |
