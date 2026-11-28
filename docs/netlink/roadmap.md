# Implementation roadmap

All milestones are planned unless independently verified. Existing Gambatte link build and prior Tetris gameplay are regression references; reproduce tests on the actual feature branch before declaring a new implementation working.

| Phase | Deliverable | Acceptance gate |
|---|---|---|
| 0 | Preserve baseline | Build current Gambatte; reproduce two-host Tetris, independent inputs and penalty exchange; record commit and logs |
| 1 | Portable libnetlink | Inspect existing serial adapter and licenses; draft ABI/wire format; unit tests for game matching, framing, sequence handling |
| 2 | Cross-core GB | Gambatte migration preserving legacy backend; SameBoy adapter; Tetris cross-core gameplay |
| 3 | USB physical bridge | RP2040 PIO prototype, electrical validation, synthetic serial exchanges |
| 4 | Emulator/physical GB | Normal-speed Tetris with each supported clock role, measured timing and clean disconnect |
| 5 | Wireless bridge | Pico W discovery, handshake, latency/jitter/loss tests |
| 6 | Physical/physical | Two bridges; qualify each title and clock role separately |
| 7 | GB/GBC expansion | Dr. Mario, Pokemon Red/Blue/Yellow, Gold/Silver/Crystal, fast serial; evaluate four-player and IR separately |
| 8 | GBA expansion | mGBA adapter and distinct GBA serial/multiplayer engines; Advance Wars, Mario Kart, FireRed/LeafGreen; RFU later |
| 9 | Integration | EmulationStation Host/Join/Connect Physical Console, companion manager, packaging, upstream contributions |

## Test matrix

Run same-core, cross-core, emulator-to-physical and physical-to-physical tests per title/revision/mode/transport. Record core commits, firmware, console models, clock roles, GameDB version, network conditions and results. A successful one-off connection is not proof of sustained gameplay. Mark untested combinations as untested.

Negative tests: Tetris versus Dr. Mario, unknown ROM, wrong language/revision, stale game advertisement, game change mid-session, unsupported clock/player count, conditional mode not met, incompatible protocol version, malformed frames, replay/duplicates, sequence wrap, dropped/reordered packets, disconnect, clock contention, buffer underrun. No serial traffic until both sides accept. Confirm physical manual identity is displayed as such.

## Immediate work

1. Audit existing Gambatte serial implementation and build scripts.
2. Define C ABI and concrete wire encoding with versioned test vectors.
3. Build standalone simulated endpoints and GameDB fixtures.
4. Preserve legacy backend; migrate Gambatte and validate regressions.
5. Implement SameBoy adapter and USB bridge independently.

No emulator code, firmware or production Batocera changes are made by this documentation proposal.
