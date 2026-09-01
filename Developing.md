# Developing

## Reload after edits

- **Ctrl+U** for UI and CEF. Enough for `app.html` and `app.js`.
- **Ctrl+L** for all Lua. Needed after either `.lua` file.

## Test the HUD without launching the game

```
python -m http.server 8731        # from the repo root
```

| URL | shows |
|---|---|
| `/tools/sizing-harness.html` | four window sizes, with fill, clipping and gap measurements |
| `...?pop` | same, populated as if a run had just finished |
| `...?op` | one size, four HUD opacity values, over a bright backdrop |
| `...?tab=config` | a single tab, History stocked to its 25 row ceiling |
| `...?shot=main` | clean 1000x292 render for README screenshots |

Serve it over HTTP. `app.js`'s `templateUrl` is an absolute path and will not resolve over `file://`.

See [Architecture](Architecture) for the file layout and the Lua editing traps.
