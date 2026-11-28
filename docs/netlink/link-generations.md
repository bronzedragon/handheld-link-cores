# Nintendo link generations and implementation map

Status: preliminary source/reference audit, 2026-11-28. Implementation presence is not proof of interoperability. Generation labels below describe hardware families, not Pokemon generations.

## Hardware protocol taxonomy

| Hardware family | Interface | NetLink protocol | Topology |
|---|---|---|---|
| DMG/MGB/CGB (GB-compatible mode) | Synchronous 8-bit cable, SB/SC | gb_serial | Two peers, internal/external clock |
| CGB | Fast serial and double-speed variations | gb_serial with negotiated clock capabilities | Two peers |
| DMG-compatible four-player accessory | Adapter-specific serial behavior | gb_four_player | Accessory-mediated up to four |
| CGB | Built-in optical IR, RP/FF56 | gbc_infrared | Optical peer session |
| GB cartridge IR hardware (HuC-1/HuC-3 and other variants) | Cartridge-specific optical interface | Future gb_cart_infrared variants | Device-specific |
| AGB/AGS/GB Micro native GBA mode | Normal 8/32-bit SIO | gba_serial | Mode-dependent |
| GBA native | Multiplayer SIO | gba_multiplayer | Up to four |
| GBA external Wireless Adapter (RFU) | Host-to-accessory SIO command protocol plus radio sessions | gba_rfu | Up to five, game-dependent |
| GBA other SIO modes | UART, general purpose, JoyBus | Reserved extensions | Peripheral-specific |

The GBA has no built-in CGB IR port; GBA running a GB/GBC cartridge uses legacy serial behavior on compatible hardware, not native GBA cable semantics. Game Boy Micro does not run GB/GBC cartridges. Physical connector and voltage compatibility must be verified separately. Four-player, IR and RFU are not variants of a single byte-stream protocol.

References: [Pan Docs serial](https://gbdev.io/pandocs/Serial_Data_Transfer_(Link_Cable).html), [Pan Docs IR](https://gbdev.io/pandocs/IR.html), [GBATEK](https://mgba-emu.github.io/gbatek/), [Wireless Adapter research](https://github.com/afska/gba-link-connection/blob/master/docs/wireless_adapter.md).

## Core source audit map

| Core | GB/GBC cable | CGB IR | GBA cable | GBA RFU | Reference |
|---|---|---|---|---|---|
| Gambatte HB | Implemented; fast modes audit | Implemented | N/A | N/A | [patch series](https://github.com/bronzedragon/handheld-link-cores/tree/feature/batocera-x86_64/cores/gb-gambatte-link/patches) |
| SameBoy | Implemented; bit callbacks | IR callback | N/A | N/A | [gb.h](https://github.com/LIJI32/SameBoy/blob/master/Core/gb.h), [timing.c](https://github.com/LIJI32/SameBoy/blob/master/Core/timing.c), [libretro.c](https://github.com/LIJI32/SameBoy/blob/master/libretro/libretro.c) |
| TGB Dual | Local dual-instance; fast modes audit | Review | N/A | N/A | [gb_core](https://github.com/libretro/tgbdual-libretro/tree/master/gb_core) |
| mGBA | SIO driver; mode audit | Review | SIO drivers/local multiplayer | Review | [GB SIO](https://github.com/mgba-emu/mgba/blob/master/src/gb/sio.c), [GBA SIO](https://github.com/mgba-emu/mgba/blob/master/include/mgba/internal/gba/sio.h) |
| gpSP | N/A | N/A | Selected game profiles | RFU engine | [serial.c](https://github.com/libretro/gpsp/blob/master/serial.c), [rfu.c](https://github.com/libretro/gpsp/blob/master/rfu.c) |
| VBA-M | GB cable; mode audit | Review | Cable drivers | RFU drivers | [gbaLink.cpp](https://github.com/visualboyadvance-m/visualboyadvance-m/blob/master/src/core/gba/gbaLink.cpp) |

Gambatte upstream patch series includes 0001 serial timing, 0002 infrared over netplay, 0003/0004 serial response pacing and 0005 infrared meeting/pulse-tail behavior. Audit all five, identify core-owned register behavior and isolate optical timing from serial timing. Other local reference packages: cores/gba-mgba-dual (lockstep local cable) and cores/gba-gpsp-rfu (RFU network queue/timing patches). Pin revisions and inspect each implementation before reuse; current map is not exhaustive.

## Common library implications

Separate protocol engines from transport and physical media. An emulated IR session over TCP is still an IR session. A GBA RFU session over Wi-Fi is not a native GBA cable session. No automatic conversion between incompatible game-facing modes. Common endpoint lifecycle, game identity, compatibility, framing, cancellation, event queues and diagnostics can be reused. Serial transfers use clock/bit/byte events; IR uses timestamped emitter and receiver state transitions/pulse durations with optical receiver semantics; RFU uses accessory command/reply state, discovery, host/client roles, room membership, payload queues and radio-session timing. Keep RFU console-side bus state distinct from network-side radio emulation. Preserve local scheduling and physical deadlines; don't require the shared engine to pause hardware.

Advertise supported protocols and active protocol(s) separately from transport, console mode, game identity, player limits and physical interface capabilities. GAME_INFO should express compatibility per communication mode; two games can be compatible over cable but not RFU or IR. A session must negotiate common game-facing mode, topology, roles and timing support. Permit multiple channels only when explicitly supported and negotiated (e.g. GBC serial and IR); use channel IDs to prevent cross-delivery. RFU broadcast discovery must not bypass game matching, but do not assume advertised RFU identifiers uniquely identify cartridge ROMs.

## Physical bridge options

- GB/GBC cable: level-safe serial transceiver and RP2040 PIO clock/shift engine.
- GBC IR: optical emitter and receiver daughterboard with appropriate wavelength, drive, receiver threshold and pulse timing; raw optical signaling rather than assuming a TV remote demodulator is appropriate. Console IR port must face bridge optics. Cable connection alone cannot access built-in IR.
- GBA cable: distinct electrical profile, mode-specific SIO and multiplayer topology; verify actual connector/pinout and level safety.
- GBA RFU: first emulate the accessory through GBA link port (console-facing SIO plus NetLink backend). This does not imply compatibility over the air with original Nintendo RFU accessories. Native RF interoperability is a separate research project, not assumed achievable by ESP32/Pico Wi-Fi. Reference [GB-Link netplay bridge](https://github.com/GB-Link/gblink-netplay-bridge) and [GBA Global Link](https://github.com/zaksabeast/GBA-Global-Link).

## Audit and test milestones

1. Inspect Gambatte serial and IR patches, SameBoy serial and IR callbacks, mGBA GB/GBA SIO drivers; pin commits and provenance.
2. Audit gpSP serial/RFU state and local RFU patches; compare VBA-M drivers; investigate TGB Dual and four-player implementation.
3. Build separate capability and trace fixtures for serial, IR and RFU. Verify unsupported mode rejection and stale events across reset/mode change.
4. Initial production GB serial baseline remains first. Add IR simulation and optical hardware testing, followed by GBA cable and RFU accessory emulation as distinct milestones.
5. Record game, exact release, mode, adapter, physical console, topology, transport, timing and test results separately. Candidate examples: Tetris cable, Pokemon Gold/Silver Mystery Gift via CGB IR, Mario Kart Super Circuit cable, FireRed/LeafGreen RFU. Do not imply every release or mode is verified.

No code or firmware imported. Exact mode completeness, native RF interoperability, licensing and hardware electrical design remain open.
