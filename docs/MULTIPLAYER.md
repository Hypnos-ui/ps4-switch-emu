# Multiplayer network rooms

Settings and room-book reference for the PS4 launcher. (The project README is intentionally minimal;
this page holds the multiplayer usage guide. See [DEVELOPMENT.md](DEVELOPMENT.md#network-rooms) for
the implementation and configuration-file details.)

## Settings → Multiplayer

**Settings → Multiplayer** connects consoles over the network so a game's local wireless feature
sees other players. It uses Eden's standard room protocol (the same one PC Eden and `yuzu_room`
use), so a PS4 can host for other PS4s **and** for PCs running Eden.

| Setting | What it does |
|---|---|
| **Multiplayer** | `Off`, `Host room` or `Join room`. Hosting starts a room server inside the emulator when the game starts and joins it as player one; joining connects to the room selected below |
| **Room** | Which room to join, from the room book. Its port and password are used when joining, and its password when hosting |
| **Nickname** | Your name in the room - use a different one on every console |
| **Room port** | UDP port for a hosted room (default `24872`, the Eden room default). Others must use the same port |
| **Room size** | Maximum consoles in a room you host (2/4/8/16); the host counts as one |
| **Find rooms** | Scans the LAN for PS4s hosting a room, adds them to the room book, and reports what it found |
| **Network info** | What will happen on the next start |

The room book is `/data/switch-emu/rooms.txt`, one `name address port [password]` per line (names
and passwords without spaces), copied over FTP:

```text
# name address port [password]
LivingRoom 192.168.1.20 24872
ProRoom 192.168.1.21 24874 secret
```

`Localhost` (127.0.0.1:24872) is always available for a quick local test. **Find rooms** broadcasts
a short UDP probe on port 24873; any PS4 hosting a room answers with its name and room port and is
added to `rooms.txt` automatically, so on two PS4s you only need to host on one and scan on the
other. A PS4 hosting a room is also reachable at **the PS4's own IP on the chosen port** - the same
address you use for FTP - so a console or PC outside the broadcast domain can be added by hand.
Everyone must run the **same game** and use the **same room port**; the consoles need to be on the
same network (or a VPN/LAN tunnel). Rooms are not announced to a public server and are not reachable
from the internet.

The launcher writes the resolved choices to `/data/switch-emu/multiplayer.txt`, which eden-cli reads
before loading the game to create or join the room. Connection state and errors go to
`/data/switch-emu/logs/emulator.log` (`Successfully joined to the room`, `Room replied with: Wrong
password`, and so on). Like the other settings these can be set for all games or for one game only
(press Square on a game).

> Rooms emulate LDN / local wireless: the game has to support local multiplayer for other consoles
> to appear. Single-player and online-only games are unaffected by this setting.
