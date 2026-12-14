# Submodule patches

The files here are applied on top of the pinned submodule commits by `utils/apply-patches.sh`:

| Patch | Submodule | What it does |
| --- | --- | --- |
| `DPF.patch` | `src/DPF` | links that ask for a new window (`target="_blank"`, `window.open`) in the DAW plugin window open in the default browser: macOS through `NSWorkspace`, Linux (webkit2gtk) through `xdg-open` without the host's library paths; http/https only. Windows (WebView2): the web view keeps its own copy of the page address (it loaded nothing, the plugin window stayed black). MOD Desktop only, not sent upstream |
| `PawPaw.patch` | `src/PawPaw` | fetch pinned git objects by SHA (jack2 is pinned to a commit no branch contains) + three jack2 patches (all targets): client real-time parameters before the first CoreAudio cycle (fixes the 0.0.13 xruns), client-thread-close, and the MOD Desktop driver passing MIDI events with their real length (mod-host dropped the 4-byte events from the DAW plugin) |
| `PawPaw-macos.patch` | `src/PawPaw` | macOS-only toolchain and bootstrap fixes (applied on top of `PawPaw.patch`, only on macOS) |
| `mod-host.patch` | `src/mod-host` | fix a double free when `jack_activate` fails |
| `mod-plugin-builder.patch` | `src/mod-plugin-builder` | plugin recipe pins and fixes used by the Desktop plugin set |

Build from a clean clone: `git submodule update --init`, `utils/apply-patches.sh`, then `make`.
