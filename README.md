# LanCall

Audio and video calling over a local network only: no internet, no cloud server. Written in
C++17 for Linux and Windows.

LanCall finds people on the LAN by itself, sets up one-to-one and group calls (up to 6
people), encrypts every call, copes with packet loss and congestion, and lets anyone
broadcast their camera to a whole floor, including floors behind a router.

## Features

| Area | What it does |
|---|---|
| Discovery | Laptops on the same floor find each other with UDP broadcast beacons. Other floors are reached through a small directory server (`lancall_directory`). |
| Call setup | TCP signaling: ring, accept, decline, hang up, text chat, adding people to a running call. |
| Media | Video: 640×480 JPEG, cut into 10 strips per frame, 15 fps. Audio: 16 kHz PCM in 20 ms packets. Both over UDP with a 12-byte header. |
| Group calls | Three ways to carry media, switchable during a call: **mesh** (everyone sends to everyone), **relay** (everyone sends once to a relay that forwards), **multicast** (one copy to a multicast group, same floor only). |
| Encryption | X25519 key exchange per call, every media packet sealed with XChaCha20-Poly1305, and a safety code both sides can compare. |
| Loss repair | NACK retransmission of lost video packets, optional XOR FEC parity, and a playout (jitter) buffer for audio. |
| Congestion control | An adaptive quality ladder: receivers report loss, and the sender lowers or raises quality and frame rate to fit. |
| Lip sync | Video is held back to match the audio clock; clocks between laptops are compared NTP-style. |
| Broadcasts | Broadcast your camera and mic to everyone on your floor (multicast); anyone can watch without a call. A **bridge** (`lancall_bridge`) carries a broadcast to another floor. |
| Two front ends | `lancall` (terminal, with a video window) and `lancall_gui` (a window app with panels and tabs). Both use the same call code. |
| Measurement | Every program writes a CSV log; `log_summary` turns it into loss, jitter, latency, fps and lip-sync numbers. Scripts run the experiments E2–E10. |

## Folder layout

| Folder | Contents |
|---|---|
| `common/` | Packet header, UDP socket, encryption, platform layer (Linux / Windows) |
| `net/` | NACK, FEC, packetizer, relay (`lancall_relay`), bridge (`lancall_bridge`) |
| `control/` | Discovery, directory (`lancall_directory`), signaling, key exchange |
| `video/` | Camera capture, JPEG strips, video sender and receiver, quality ladder |
| `audio/` | PortAudio capture and playback, playout buffer, mixer |
| `call/` | The call app core (`call::App`) and the terminal program `lancall` |
| `gui/` | The window program `lancall_gui` (Dear ImGui on GLFW / OpenGL 3) |
| `metrics/` | Stream statistics, CSV logging, log reader |
| `tools/` | `devcheck`, `log_summary`, `crypto_bench`, `netem.sh`, experiment scripts |
| `tests/` | Unit and loopback tests (30 suites, run with CTest) |
| `third_party/` | Dear ImGui v1.91.8 (with its licence) |
| `docs/` | Test plan |
| `results/` | Measured numbers used in the report |
| `NOTES.md` | Detailed setup notes, known issues and design decisions |

## Building

### Linux (Ubuntu)

```bash
sudo apt install build-essential cmake pkg-config libopencv-dev portaudio19-dev \
    libsodium-dev libglfw3-dev
cmake -S . -B build
cmake --build build -j4
ctest --test-dir build/tests --output-on-failure
```

Without `libglfw3-dev` everything except `lancall_gui` still builds.

### Windows (MSYS2)

Install MSYS2 from https://www.msys2.org, open the **MSYS2 UCRT64** terminal and run once:

```bash
pacman -S --needed git mingw-w64-ucrt-x86_64-{gcc,cmake,ninja,pkgconf,opencv,portaudio,libsodium,glfw}
```

Then:

```bash
cmake -S . -B build -G Ninja
cmake --build build
ctest --test-dir build/tests --output-on-failure
```

To run the programs from PowerShell instead, first put the MSYS2 libraries on the path:
`$env:Path = "C:\msys64\ucrt64\bin;$env:Path"`.

## Before the first call

- **Network:** use a wired LAN port. A personal Wi-Fi router hides the laptop behind NAT.
- **Firewall (Linux):** `sudo ufw allow 5004:5016/udp && sudo ufw allow 5011/tcp`
- **Firewall (Windows):** click *Allow* for private and public networks when asked.
- **Headphones** in every call, to avoid echo.
- **Check devices:** `./build/tools/devcheck` shows the camera, microphone, speaker and link speed.

Ports used: video 5004, audio 5006, discovery 5010 (UDP); signaling 5011 (TCP); directory
5012, relay 5014, bridge 5016 (UDP). Multicast groups are 239.255.77.x with TTL 1, so they
stay on one floor.

## Running

On one laptop, start the directory (only needed when people are on different floors):

```bash
./build/control/lancall_directory
```

On every laptop, start the window app (or `./build/call/lancall` for the terminal version,
which takes the same options):

```bash
./build/gui/lancall_gui --name <your name> --directory <IP of the directory laptop>
```

Without `--name`, the window asks for one. Call someone with the **Call** button next to
their name, or type commands into the box in the **Messages** tab.

A quick test on a single laptop (a call to yourself):

```bash
./build/gui/lancall_gui --name Demo --peer 127.0.0.1
```

### Commands

| Command | What it does |
|---|---|
| `list` | People found on this floor (and other floors with `--directory`) |
| `call <name or ip>` / `accept` / `decline` / `hangup` | One-to-one calls |
| `add <name or ip>` | Host only: ring one more person into the call |
| `members` | Who is in the call and how media flows |
| `mesh` / `relay <ip or me>` / `multicast` | Host only: switch how media is carried |
| `text all <msg>` / `text <name> <msg>` | Chat to everyone in the call, or to one person |
| `broadcast <title>` / `unbroadcast` | Send your camera and mic to your floor |
| `watch <name>` / `unwatch` | Watch someone's broadcast |
| `bridge <ip>` / `unbridge <ip>` | Also send your broadcast to a bridge on another floor |
| `stats` | Live media and lip-sync statistics |
| `help` / `quit` | All commands / exit |

### Watching a broadcast from another floor

The presenter types `bridge <ip of a laptop on the other floor>`. On that laptop, run the line
it prints:

```bash
./build/net/lancall_bridge --from <presenter ip> --name <presenter name> --title "<title>"
```

Viewers on that floor then type `watch <presenter name>-bridge`.

### Simulating a bad network (Linux)

```bash
tools/netem.sh on 5        # 5% packet loss on outgoing traffic
tools/netem.sh cap 1       # cap outgoing bandwidth at 1 Mbit/s
tools/netem.sh off         # back to normal (always do this afterwards)
```

## Logs and experiments

Every program writes a CSV log under `logs/` (`--log PATH` to choose the name). Summarise one
with:

```bash
./build/tools/log_summary logs/<file>.csv
```

Experiment scripts in `tools/` (each explains its setup at the top):

| Script | Experiment |
|---|---|
| `exp_e2_loss.sh` | Video quality under random packet loss |
| `exp_e3_jitter.sh` | Network jitter against the audio playout buffer |
| `exp_e4_cap.sh` | Bandwidth cap: adaptive against fixed quality |
| `exp_e5_group.sh` | Group calls: mesh against relay |
| `exp_e7_soak.sh` | A long call left running |
| `exp_e8_repair.sh` | Loss repair: none, NACK, FEC, both |
| `exp_e10_multicast.sh` | One presenter to several viewers: unicast, relay, multicast |
| `exp_d1_discovery.sh` | How fast laptops find each other |

## Team

Aric, Atul, Rishika, Akshat
