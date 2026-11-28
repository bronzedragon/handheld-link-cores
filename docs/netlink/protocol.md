# NETLINK/1.0 — draft network protocol

This is a semantic specification, not a finalized wire ABI. Field encoding, port allocation and transport timing budgets remain to be implemented and tested.

## Discovery

Advertise _netlink._tcp.local. while ready or hosting; TXT fields: api=netlink, api_version=1, endpoint=emulator|physical, platform=gb|gbc|gba, game_id, game_title, game_identity_source, link_group, protocol, players, players_connected, session_state, transport. Optionally core, core_version, hardware, firmware, console, region, revision. Multiple groups and exact identity constraints are exchanged in GAME_INFO. Do not advertise hashes by default. No title advertisement for an unidentified endpoint pretending to be ready. Withdraw/update on game change, disconnect or shutdown. Support manual address entry. Discovery is a hint, not authentication or authorization.

Example:
```ini
api=netlink
api_version=1
endpoint=emulator
core=gambatte
platform=gb
game_id=gb-tetris
game_title=Tetris
game_identity_source=rom_sha1
link_group=gb-tetris
protocol=gb_serial
players=2
players_connected=1
session_state=hosting
transport=tcp
```

## Handshake and state

```mermaid
flowchart TD
 I[Idle] --> G[Game identified]
 G --> D[Discovery]
 D --> H[HELLO / CAPABILITIES / GAME_INFO]
 H --> V{Both peers accept compatibility?}
 V -->|No| R[Reject / serial disabled]
 V -->|Yes| S[SESSION_OPEN / SESSION_ACCEPT]
 S --> A[Clock roles and readiness agreed]
 A --> L[Serial link active]
 L -->|Game changed or transport lost| X[Disable serial / invalidate session]
 X --> G
```

Both peers independently evaluate the intersection of protocols, game compatibility, revision, language/region, selected mode, timing and player capacity. Unknown or incompatible pairs fail closed. Conditional rules require applicable mode/constraints; do not treat group equality alone as acceptance. Bind acceptance to endpoint identities, game identity generation, negotiated capabilities and a fresh session identifier. Stale discovery, game changes and reconnects require a new handshake. Do not send gameplay serial traffic before successful negotiation.

## Message families

| Message | Purpose |
|---|---|
| HELLO | Version and endpoint identity |
| CAPABILITIES | Supported modes, clocks, transports and limits |
| GAME_INFO | Canonical game ID, title, identity source, optional hashes, revision, region, language, supported groups/modes, GameDB version |
| GAME_CHANGED | Invalidate prior game identity and session |
| COMPATIBILITY_CHECK / ACCEPT / REJECT | Evaluate and report matching with reason codes |
| SESSION_OPEN / ACCEPT / REJECT | Establish agreed session |
| CLOCK_MODE | Coordinate serial clock roles |
| SERIAL_ARM | Readiness and preloaded transmit data |
| TRANSFER_BEGIN / DATA / COMPLETE | Sequenced transfer events |
| TIMING_SYNC | Timing information and clock mapping |
| HEARTBEAT | Liveness |
| RESET | Reset link state; no reuse of stale transfer sequence |
| DISCONNECT | Disable link and close session |

## Framing and transport

Proposed logical header: magic/version, message type, payload length, session ID, sender endpoint ID, game generation, sequence and flags. Define bounded lengths, byte order, version negotiation and encoding before implementation. TCP is the initial control/reference channel; USB uses equivalent framed messages. Optional UDP must define replay/duplicate protection, loss/reorder handling and deadlines. Retransmission must never replay physical clock pulses. Sequence numbers are scoped to session and direction. Abort on malformed frames, clock contention, timeout or FIFO underrun; do not fabricate received game data.

Authenticate peers with explicit pairing or authenticated transport before trusting remote claims; default to local network use. Advertised game names are not proof of actual physical cartridge identity. No Internet exposure by default.

## Timing

GB normal serial: 8192 Hz, about 0.977 ms/byte; CGB fast: 262144 Hz, about 30.5 us/byte; double-speed modes double these frequencies. Network RTT can exceed a byte interval. Pre-arm outgoing data before clock edges; external-clock receivers may permit pacing, but internally clocked physical consoles cannot generally be stalled. Measure and qualify individual games and roles; optional game-aware proxies are separate profiles, not transparent universal cables.
