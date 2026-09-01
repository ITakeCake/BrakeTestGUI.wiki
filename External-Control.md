# External Control

An external process can drive the mod without beamngpy or sockets, through a file based command channel: `lua/ge/extensions/absCmdChannel.lua`.

The payload is arbitrary GE Lua, the same thing `app.js` passes to `bngApi.engineLua()`. It can start a run, reset the car, or reach vehicle side Lua through `be:getPlayerVehicle(0):queueLuaCommand(...)`. There is no fixed command set, whatever string you write gets compiled and run as is.

## Files

All paths are relative to the game process working directory, `%LOCALAPPDATA%\BeamNG\BeamNG.drive\current\` (or the `BeamNG.tech` equivalent), never inside `mods\`, since writing there triggers a mod hot reload.

| file | written by | meaning |
|---|---|---|
| `brake_cmd.txt` | caller | one pending GE Lua command |
| `brake_cmd.ack.txt` | the mod | `OK <cmd>` or `ERR <reason> \| <cmd>`, written after executing |
| `brake_done.txt` | the mod, vehicle side (`brakeTest.lua`) | written when an auto driver run finishes: `runID`, `avg_g`, `dist_m`, `status`, `gear`, `rpm`, `dmg` |

`absCmdChannel` polls for `brake_cmd.txt` every 0.25 seconds. On finding one, it reads the file, deletes it immediately, then compiles and runs the contents. Deletion happens before execution, so the command is consumed exactly once even if it errors.

## Sending a command

Write atomically: write to a temp file in the same directory, then rename it onto `brake_cmd.txt`. A direct write can be read mid write by the poll loop.

```python
CMD, CMD_TMP = "current/brake_cmd.txt", "current/brake_cmd.tmp"

def send(lua):
    with open(CMD_TMP, "w", encoding="utf-8") as fh:
        fh.write(lua)
    os.replace(CMD_TMP, CMD)
```

To know the command was picked up, poll until `brake_cmd.txt` no longer exists. That confirms the GE side read and ran it, not that any vehicle side effect from it has actually happened yet, see Known limitations below.

## Known limitations

These are gaps in the channel itself. The reference caller, `BeamNG-ABS/testsuite/run_suite.py`, works around all four. A new caller needs to as well.

- **Ack fires before vehicle side effects land.** Most commands hand work to the vehicle VM through `queueLuaCommand`, which is asynchronous. `OK` means the GE side call did not throw, not that the vehicle has finished acting on it. `run_suite.py` adds a fixed 0.3 second sleep after consumption as a margin, which is a guess, not a guarantee, for anything heavier than that.
- **Sending whitespace only content skips the ack write entirely**, leaving whatever ack was written by the previous command in place. Only matters if a caller reads the ack file, which `run_suite.py` currently does not.
- **No staleness check on the command file.** A command written while the game is not running, or before the mod has loaded, sits until the next poll picks it up, with no timestamp guard. Clear `brake_cmd.txt` before starting a session if that matters to you.
- **`brake_done.txt` is never cleared by the mod**, only overwritten on completion. A caller must delete it before triggering a run, or it can read a stale result from the previous run as if it were fresh.

## See also

- [Measurement Details](Measurement-Details) for what `brake_done.txt`'s fields mean
- [Brake Input](Brake-Input) for why auto driver runs differ from a human pressing the key
