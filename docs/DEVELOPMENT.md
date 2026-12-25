# Development notes

## Debugging a crash

After a crash, `/data/switch-emu/logs/crash.log` on the PS4 lists the signal, the registers and a backtrace of
code addresses. These are addresses in the emulator's ELF. `scripts/package-eden.sh` keeps each
packaged version's ELF in the build volume as `/build/oelf/eden-cli-v<version>.elf`, so the
addresses can be turned into function names in the container:

```sh
docker/run.sh llvm-symbolizer-21 --demangle --obj=/build/oelf/eden-cli-v01.00.elf 0x1234560 0x1234abc
```

Use the version of the package that crashed. `crash.log` also names the crashing thread. When the app is started
again after a crash, the crashed run's trace is kept as `/data/switch-emu/logs/boot-trace.prev.log`.

The PS4 build logs only warnings and errors to `logs/emulator.log`. To log everything while
chasing a bug, create an empty file `/data/switch-emu/verbose-log` (it slows the emulator down). `/data/switch-emu/logs/boot-trace.log` shows how far startup
got: one line per stage, the memory setup, and which executable-memory method the jailbreak
allowed.

## Profiling

Turn on **Settings → Debug → Profiler**, then play for a minute. A helper thread samples every
emulator thread 1000 times a second and appends a report to `/data/switch-emu/logs/samples.log` every 10
seconds:

- per thread: CPU use, and how the time splits between recompiled game code (`jit`), the emulator
  (`eden`) and PS4 system libraries (`sys`)
- the busiest addresses in each

Copy `samples.log` into `out/` and summarize it by function:

```sh
docker/run.sh python3 tools/summarize-samples.py out/samples.log /build/oelf/eden-cli-v01.00.elf
```

While a game runs, `boot-trace.log` gets a `perf:` line every 5 seconds (frame rate, emulation
speed and share of time waiting for the GPU) and a `frame:` line for every unusually long frame,
with the fastmem faults and new shaders since the previous one.

## Settings files

The launcher stores settings as files in `/data/switch-emu/`, which the emulator reads when it starts:

| File | Meaning |
|---|---|
| `options.txt` | All-games settings, as the launcher shows them |
| `titles/<game file>.opts` | One game's own settings |
| `null-renderer` | Graphics off: the status screen instead of the game's video |
| `handheld` | Console mode Handheld |
| `res-075`, `res-050` | Resolution 0.75x or 0.5x |
| `singlecore`, `no-fastmem`, `cpu-unsafe`, `async-shaders` | The matching Performance settings |
| `spread-threads` | Spread game threads |
| `gpu-high` | GPU accuracy High |
| `cross-is-a` | Button layout Cross = A |
| `profile` | Profiler |
| `locale.txt` | Emulated console region and language: `<region> <language>` (Settings → System) |
| `gpu-driver.txt` | Active GPU driver profile for the next run: `<layout> <radv_debug flags or -> <trace>` (written by the launcher at start) |
| `gpu-pro.txt` | PS4 GPU layout level `0..2` for the Mesa winsys (`ac_ps4_drm.c`), written by `eden-cli` from `gpu-driver.txt` |
| `drivers/*.drv` | Custom GPU driver profiles (`name=`, `layout=`, `debug=`, `trace=`) listed in Settings → GPU Driver |
| `controllers.txt` | Controller manager for the next run: `<players> <order> <type> <vibration> <motion>` (Settings → Controllers) |
| `rooms.txt` | Room book for Settings → Multiplayer: `name address port [password]` per line (`Localhost` is always available) |
| `multiplayer.txt` | Resolved multiplayer choices for the next run: `key=value` lines (written by the launcher at start) |

The launcher writes the switch files (`locale.txt`, `gpu-driver.txt`, `controllers.txt`, ...) at
start from the selected game's settings, so edits to `options.txt` alone don't affect the next run.

`controllers.txt`: `players` is `0` (Auto: one player per SDL pad, the default) or `1..4` as a
fixed cap, `order` is `0` (connection order) or `1` (reversed),
`type` is `0` Pro Controller, `1` Dual Joy-Con, `2` Left Joy-Con, `3` Right Joy-Con, `4` Handheld,
and `vibration`/`motion` are booleans. `eden-cli` reads them before `System::Initialize` (to set
`vibration_enabled`/`motion_enabled`), then auto-maps every SDL gamepad to a separate emulated
controller (`Player1`..`Player8`) with `SetNpadStyleIndex` + `Connect` + `SaveCurrentConfig` +
`ReloadFromSettings`; `cross-is-a` swaps the A/B button params for every player. With Auto the
count is simply `GetInputDevices()` filtered to `engine=sdl`; a fixed cap lower than the number of
pads logs a warning **and** calls `ps4_loading_pad_warning()`, which sets `g_pad_notice` in
`status_screen.cpp`. `DrawLoading()` then draws a "Controller warning" panel in place of the tip,
since the loading screen is the only text screen between the launcher and the game's first frame
and the log is only reachable over FTP. `ps4_launcher_set_loading()` clears the notice each run.
Extra players are disconnected so a previous run's configuration can't leave ghost controllers.

Note that `WriteOptions()` writes the switch files from the **game's own** `.opts` when one exists
(`ps4_menu_show()` loads `game_opts_path(game)` over `global`): changing Players for all games does
not affect a game with its own settings.

The mapping runs once at startup, so pads must be on and connected before the game starts; a pad
added later is not mapped to a new player. The PS4 SDL joystick driver
(`.patch/sdl3/0002-ps4-drivers.patch`, `src/joystick/ps4/SDL_sysjoystick.c`) enumerates pads via
`sceUserServiceGetLoginUserIdList` + `scePadOpen(user, ...)`, so every pad needs its own logged-in
user - a second pad with no user is invisible to SDL. All pads share one GUID, so `SDLDriver`
distinguishes them by `port` (0, 1, ...), which ends up in each player's `ParamPackage`.

### Network rooms

`multiplayer.txt` has one `key=value` per line: `mode` (0 off, 1 host, 2 join), `nickname`, `room`,
`address`, `port`, `slots` and `password`. `ps4_menu.cpp` writes it from the
`net_mode`/`net_room`/`net_nick`/`net_port`/`net_slots` indices in `Options`, resolving the chosen
`rooms.txt` entry into an address, port and password. Hosting uses `address=127.0.0.1` plus the
**Room port** and **Room size** choices, and derives the room name from the nickname.

`eden/src/yuzu_cmd/yuzu.cpp` reads it in `PS4ReadMultiplayer()` and calls `Network::Init()` after
`System::Initialize()` - `yuzu-cmd` never did this before, so its existing `--multiplayer` option
could never obtain a `RoomMember`. Before the game loads, mode 1 calls `Network::Room::Create()`
(an ENet server on `ENET_HOST_ANY:port`, `max_connections + 1` slots so the "room is full" message
gets through); both modes then call `RoomMember::Join()` with the state/error callbacks already in
that file. The LDN HLE service and the guest's BSD socket bridge both read those room handles, so
the game sees other consoles as local wireless peers. `Network::Shutdown()` runs in `SDL_AppQuit`.

`ENABLE_WEB_SERVICE=OFF` in the PS4 CMake configure, so rooms are not announced to a public server
and there is no in-game room browser: peers connect by IP:port from `rooms.txt`. For local discovery
`PS4StartRoomBeacon()` (in `yuzu.cpp`, host mode only) listens on UDP 24873 and answers
`EDENROOM?` with `EDENROOM <room name> <port>`; `FindLanRooms()` in `ps4_menu.cpp` broadcasts that
probe from **Find rooms**, waits about a second, and appends the replies to `rooms.txt` (deduplicated,
capped at `kMaxRooms`). Room names are written without spaces so the reply stays parseable. PC Eden
has no beacon, so those rooms are added over FTP. The menu rows are
appended after the existing Debug rows in `ids`, which keeps the hard-coded
`ids.insert(ids.begin() + 20, {kLayout, kSort})` index and the scripted menu tests unchanged.

Settings like multi-core and fastmem only take effect in a new process. **Run all benchmarks**
therefore restarts the app between its configurations and adds a line per run to
`/data/switch-emu/logs/bench-results.txt`.

## Folders on the console

The first start creates `/data/switch-emu/` and its folders (`games`, `keys`, `install`, `logs`,
`nand/system/Contents/registered`, `save-backups`, `titles`, `sdmc`) plus a `README.txt` guide;
see `createFolders()` in `eden/externals/ps4sup/crashlog.cpp`. Everything written for debugging
goes to `logs/`, including the GPU driver's diagnostics (`scripts/build-mesa.sh` points the driver
there).

## The logo

`assets/logo.svg` is the logo; `assets/icon.svg` is the same on a square background and becomes
the PS4 icon when packaging. The launcher's header shows a 64x64 copy built into the app: after
changing the logo, render `assets/icon.svg` to a 512x512 PNG and run
`tools/gen_logo_header.py <png>` to regenerate `eden/externals/ps4sup/status_logo.h`.

## Working on the launcher without a PS4

The launcher (`eden/externals/ps4sup/status_screen.cpp` for drawing, `ps4_menu.cpp` for logic)
builds and runs on a desktop computer too:

```sh
tools/ui-preview/run.sh     # every screen as PNGs in tools/ui-preview/out/
tools/menu-test/run.sh      # scripted button presses against the menu logic
```

Both need `clang++` (C++20). The preview converts images with `sips` on macOS or ImageMagick
(`magick`) elsewhere. Inside the build container use `g++` instead (clang-21 is only on the PS4
toolchain's path):

```sh
docker/run.sh bash -c 'g++ -std=c++20 -O0 -g -w -DOUT_DIR="\"/work/out\"" \
    tools/menu-test/test.cpp -o /tmp/eden-menu-test && /tmp/eden-menu-test'
```

## Test programs

`scripts/build-*-test.sh` build small Switch homebrew programs into `out/` with devkitPro's
container. Copy one to `/data/switch-emu/games/` and start it from the launcher:

| Program | Checks |
|---|---|
| `gfx-test.nro` | Drawing to the screen (CPU framebuffer) |
| `gpu-test.nro` | 3D on the GPU (deko3d examples, one after another) |
| `pad-test.nro` | Controller input |
| `audio-test.nro` | Audio output |
| `test.nro` | CPU and memory speed, without graphics; also run by **Run all benchmarks** |

`scripts/build-eden-linux.sh` and `scripts/bench-pc.sh` build a desktop Linux version and run
`test.nro` on it, as a speed reference.
