# Unified architecture

Status: proposed.

```mermaid
flowchart TD
 G[Gambatte adapter] --> L[libnetlink]
 S[SameBoy adapter] --> L
 M[mGBA adapter] --> L
 T[TGB Dual / other adapters] --> L
 L --> P[GB/GBC serial protocol engine]
 L --> Q[Future GBA protocol engines]
 L --> D[GameDB and compatibility policy]
 P --> N[Transport abstraction]
 Q --> N
 N --> E[Remote emulator endpoint]
 N --> B[USB / Wi-Fi bridge]
 B --> H[Physical handheld]
 N --> C[Peer physical bridge]
```

## Responsibilities

- Core adapters translate serial register operations, clock edges and timing into a stable C ABI. The emulator owns CPU scheduling, interrupts and hardware state.
- libnetlink owns session state, capabilities, game matching, transport framing, sequencing and timing policies. No RetroArch or Batocera dependency in the core library.
- Bridge firmware owns electrical timing, shift registers, FIFOs and clock arbitration; reuse portable protocol and compatibility code where memory permits.
- Frontends provide discovery, host/join, game selection, diagnostics, and configuration. Desktop manager supports Linux, Windows and macOS; Batocera integration remains separate.
- Transport backends: TCP control/reference transport, USB framed stream, optional UDP data transport, existing RetroArch netpacket compatibility backend. Do not presume legacy wire interoperability.

## Proposed source tree

```
include/netlink/{netlink,endpoint,protocol,transport,timing,game_info}.h
libnetlink/{session,discovery,timing,compatibility}/
protocols/{gb_serial,gb_four_player,gbc_infrared,gba_serial,gba_multiplayer,gba_rfu}/
transports/{tcp,udp,usb,retro_netpacket}/
adapters/{gambatte,sameboy,tgbdual,mgba,gpsp}/
firmware/{common,rp2040,rp2350,esp32}/
frontends/{batocera,retroarch,desktop,cli}/
database/{games,compatibility,generated}/
tests/{unit,integration,hardware,traces}/
tools/
```

GB/GBC share a serial engine with mode capabilities. GBA multiplayer, RFU, infrared and four-player accessories require distinct protocol semantics. They are not initial deliverables.

## Draft API contract

Opaque context/endpoint handles, fixed-width integers, versioned structs and explicit error codes. No native struct serialization over the wire. Proposed operations: init/shutdown, endpoint create/destroy, host/join/disconnect, set/get/clear game info, identify ROM, load GameDB, compatibility check, serial arm/begin/edge/poll/complete. Nonblocking callbacks or event polling; document ownership, thread affinity and cancellation. A transfer records sequence, emulated cycle/timebase, clock role, clock frequency, bit count and outgoing data. Distinguish pre-armed bytes from received bytes; do not complete the same transfer twice. Emulated cycles are local and require explicit conversion rather than assuming shared clocks.

## Frontend configuration (proposed)

```ini
netlink.enabled=1
netlink.transport=auto
netlink.protocol=auto
netlink.discovery=mdns
netlink.advertise_game=1
netlink.advertise_rom_hash=0
netlink.compatibility.strict=1
netlink.compatibility.require_game_identity=1
netlink.compatibility.allow_cross_title=1
netlink.compatibility.allow_unknown=0
netlink.discovery.compatible_only=1
netlink.session.revalidate_on_game_change=1
netlink.session.disconnect_on_game_change=1
netlink.physical.enabled=1
netlink.physical.game_identification=manual
```

## Design constraints

One independent game instance per endpoint; avoid rollback assumptions for physical consoles. Use game-aware discovery and enforce compatibility before forwarding serial traffic. Do not confuse compatibility of titles with measured transport timing feasibility. Existing emulator adapters must be inspected before implementation. Preserve baseline save behavior and avoid automatic save transfer between physical and virtual endpoints.
