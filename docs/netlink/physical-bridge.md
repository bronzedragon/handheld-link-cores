# Physical NetLink bridge

## Platform

Reference prototype: RP2040 Pico (USB first), then Pico W for Wi-Fi. Pico 2 W (RP2350) and ESP32-S3 are alternate targets. Use PIO for deterministic serial edge/clock handling on RP2040; evaluate hardware peripherals and real-time handling on ESP32. Networking must not service individual bit edges.

```mermaid
flowchart TD
 H[Original GB/GBC console] <--> E[Link cable / voltage translation / ESD]
 E <--> P[PIO shift and clock engine]
 P <--> F[FIFO / DMA / timestamps]
 F <--> C[Protocol and session firmware]
 C <--> U[USB]
 C <--> W[Wi-Fi]
```

## Electrical requirements

Verify connector pinout, actual voltage levels and direction per DMG/MGB/CGB/AGB model and cable assembly before wiring. Provide SI, SO, bidirectional SC, ground, optional SD for future GBA modes; independent USB power initially. Provide level translation, ESD protection, high impedance on reset/disconnect, protection against backfeeding and clock contention. Never directly assume 5 V tolerant MCU GPIO. No schematic or pin assignments approved yet.

## Timing and modes

GB normal 8192 Hz; CGB fast 262144 Hz; double speed doubles the clock. Full duplex bits exchange simultaneously. Preload transmit data; capture receive data locally. The physical internally clocked console cannot reliably wait on network RTT. First test bridge-generated clock with console as external-clock receiver, then independently validate internally clocked console role. Detect contention and underrun, abort safely. Firmware scheduling/core assignment is subject to driver constraints. Physical-to-physical Wi-Fi may require title-specific handling and cannot be promised universally.

## Identity / management

Physical bridge advertises selected game only when ready. Manual selection by companion/web UI, optional display/buttons, and user confirmation on cartridge change. Do not infer a verified cartridge identity from link cable traffic alone. GameDB version and firmware capabilities reported during handshake. Provide logs, clock role, latency, FIFO counts, timeout and transfer trace diagnostics. Firmware updates and local pairing are future management features.

## Hardware validation

Use a logic analyzer and known test patterns. Verify idle levels, both clock roles, bit ordering, setup/hold timing, clock frequencies, reset/disconnect, no duplicate pulses, no contention and no backfeeding. Test USB first, then LAN/Wi-Fi under induced delay/loss. No commercial handheld is connected until electrical interface validation.
