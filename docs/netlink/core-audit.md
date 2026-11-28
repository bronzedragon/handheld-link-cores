# Cross-core link implementation audit — Phase 1A

Status: preliminary source review, 2026-11-28. No source imported or runtime tests performed. Pin upstream revisions and complete function-level audits before implementation.

## Reference implementations

| Core | Evidence | Design pattern |
|---|---|---|
| Gambatte | [local feature patch](https://github.com/bronzedragon/handheld-link-cores/blob/feature/batocera-x86_64/cores/gb-gambatte-link/patches/0001-netpacket-link-cable-with-timing-v4bw.patch) | Independent endpoints, sequence/generation tags, bounded queues, cancellation, cycle-gap pacing |
| SameBoy | [gb.h](https://github.com/LIJI32/SameBoy/blob/master/Core/gb.h), [timing.c](https://github.com/LIJI32/SameBoy/blob/master/Core/timing.c), [libretro adapter](https://github.com/LIJI32/SameBoy/blob/master/libretro/libretro.c) | Bit start/end callbacks, external clock data access, core-owned shift/IRQ behavior |
| mGBA | [GB SIO](https://github.com/mgba-emu/mgba/blob/master/src/gb/sio.c), [GB header](https://github.com/mgba-emu/mgba/blob/master/include/mgba/internal/gb/sio.h), [GBA header](https://github.com/mgba-emu/mgba/blob/master/include/mgba/internal/gba/sio.h) | Replaceable peripheral driver, event scheduler, distinct 8/32-bit and multiplayer completion |
| TGB Dual | [gb_core](https://github.com/libretro/tgbdual-libretro/tree/master/gb_core) | Two local instances; investigate direct serial coupling as in-memory test reference (function audit pending) |
| gpSP | [serial.h](https://github.com/libretro/gpsp/blob/master/serial.h) | Separate RFU, Pokemon and Advance Wars implementations; serial event scheduling |
| VBA-M | [gbaLink.cpp](https://github.com/visualboyadvance-m/visualboyadvance-m/blob/master/src/core/gba/gbaLink.cpp) | Driver table with connect/start/update/close; avoid global state |

## Gambatte extraction

The first patch introduces a 731-line hb_netpacket_serial.h with 25-byte typed packets, sequence numbers, generation tags, bounded receive queue and cycle-gap pacing. Review all five patches and native TCP NetSerial before extraction. Preserve existing wire backend and core fixes separately. Move frame-based pacing, bounded waits, cold-boot barrier, host-first arbitration and fallback bytes into explicitly scoped legacy/virtual timing policies, not universal physical behavior. Do not assume an internally clocked physical console can stall or roll back.

## Common contract

- Endpoint capabilities: protocol, clock roles, bit/byte granularity, ability to pause, timebase, maximum peers, pre-arm support.
- Core adapter owns SB/SC writes, partial shifts, interrupts, scheduler and save states. Physical adapter owns PIO/GPIO and electrical safety.
- Shared session layer owns game identity, compatibility, authentication, generation, negotiation and teardown.
- Protocol engines own transfer coordination and mode-specific semantics. Byte aggregation is an optimization only where equivalent to bit-level behavior.
- Transport interface owns framing, send/receive/poll and lifecycle; never manipulates CPU registers or GPIO.
- Explicit monotonic wall-clock and local emulated time; use injectable clocks, no implicit global timebase.
- Nonblocking core API with explicit pending/completed/cancelled/timeout results, bounded queues and per-endpoint context; never block an MCU clock edge on network IO.
- No silent fabrication of game bytes; electrical disconnected-line behavior and legacy fallback policies remain explicit and distinct from transport errors.
- Game-specific heuristics in versioned profiles, not hardcoded into generic transport.
- Save-state load/reset invalidates outstanding session generations; no automatic physical save sharing.

## Quality gates

Use a portable C11 library with stable versioned C ABI and C++ adapters. Prefer fixed-width types, explicit byte order, bounded parsing, checked lengths, no raw struct wire serialization, explicit ownership and no mutable global state. Support caller-provided storage or bounded allocation for firmware. No socket, libretro or emulator headers in the portable protocol layer. Add deterministic in-memory transport and fake time. Validate sequence wrap, partial shifts, unarmed receiver, both clock roles, reset, duplicate/late packets, queue overflow, disconnect, game mismatch and no serial before compatibility acceptance. Add golden traces from Gambatte Tetris and hardware timing traces later. CI targets Linux x86_64/aarch64, Windows/macOS and MCU cross-build; host sanitizer/fuzz checks for parsing.

## Licensing and provenance

Audit exact source revisions, per-file licenses, patch provenance and redistribution obligations before copying or adapting code. mGBA GB SIO header is MPL-2.0; gpSP serial header is GPL-2.0-or-later; TGB Dual README states GPLv2. Do not assume these are interchangeable or that a shared library may adopt any arbitrary license. Record source URLs, pinned commits, SPDX identifiers, modifications and attribution. Prefer original implementations of observed interfaces and behavior where practical. License selection remains open.

## Exit criteria before ABI freeze

1. Review complete Gambatte patch series and native NetSerial, trace transfer and reset paths.
2. Map SameBoy and mGBA GB callback/event behavior against a common transfer lifecycle, including cancellation and external clock.
3. Inspect TGB Dual CPU/serial paths, gpSP serial implementations and VBA-M driver lifecycle in detail; pin revisions.
4. Review RP2040 bridge firmware and Pan Docs against the same lifecycle.
5. Produce adapter capability matrix and deterministic test vectors; reproduce baseline Tetris.
6. Approve licensing/provenance and draft C ABI/wire encoding.

This is an initial audit, not confirmation of cross-core interoperability or a completed library.

## Link-generation coverage

See [Link generations and implementation map](link-generations.md). Audit cable, built-in and cartridge IR, and GBA RFU independently, including game-facing mode and transport distinctions, before ABI freeze.
