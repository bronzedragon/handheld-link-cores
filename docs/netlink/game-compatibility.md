# Game-aware discovery and compatibility

Mandatory for normal NetLink gameplay. Match canonical identity and verified link compatibility rather than display title or identical ROM alone.

## Identification

Emulator adapters identify ROM via SHA-1 (preferred database lookup), CRC32 and header fallback. Treat ambiguous or unmatched ROMs as unknown. Physical GB/GBC link ports cannot expose cartridge headers: use manual selection in bridge web UI, companion app or frontend. Optional serial fingerprinting may infer a candidate but must not claim verified identity without evidence. External cartridge reader is optional future hardware. Report source (rom_sha1, rom_crc32, header, manual, inferred, unknown) and confidence. A physical user must reconfirm selection after cartridge changes; the port cannot reliably detect all swaps.

## Common GameDB

Keep canonical IDs and ROM records separate from compatibility rules. Reuse existing recognition data. Generate JSON for desktop, compact CBOR or C tables for firmware, optionally SQLite. Track schema and data versions. Each game includes title/platform, releases with hash/region/language/revision, protocol/mode/player constraints, compatibility groups and pairwise exceptions. Track evidence separately for original hardware support, emulator pairs and physical transport tests.

Illustrative record (not verified across all releases):
```json
{
  "schema_version": 1,
  "game_id": "gb-pokemon-red",
  "title": "Pokemon Red",
  "platform": "gb",
  "link": {
    "protocol": "gb_serial",
    "min_players": 2,
    "max_players": 2,
    "compatibility_groups": [
      {"id": "pokemon-gen1", "mode": "trade_and_battle"},
      {"id": "pokemon-time-capsule", "mode": "trade", "conditional": true}
    ],
    "requires_identical_rom": false
  }
}
```

## Candidate groups (verification required)

| Games | Group / policy |
|---|---|
| Tetris | gb-tetris; verified revisions only |
| Dr. Mario | gb-dr-mario |
| Pokemon Red / Blue / Yellow | pokemon-gen1; language and release constraints |
| Pokemon Gold / Silver / Crystal | pokemon-gen2; language and release constraints |
| Gen I / Gen II | pokemon-time-capsule; conditional trade only |
| FireRed / LeafGreen | pokemon-gen3; progression and mode constraints |
| Tetris / Dr. Mario | reject |
| Tetris / Tetris DX | reject unless established |
| Unknown | reject by default |

Group membership is necessary for candidate discovery, not sufficient for session admission. Use pairwise allow rules and constraints; no transitive compatibility inference. A mode requiring in-game progression may remain conditional until the game establishes it. Unknown timing support is not a claim of gameplay compatibility.

## Evaluation and lifecycle

Return compatible, conditional, incompatible game/protocol/region/language/revision/clock/player count, unknown game or unknown compatibility. On ROM unload/change, disable serial, withdraw old advertisement and invalidate session. On physical bridge manual game changes do the same. Default to reject unknown combinations. Developer override, if implemented, must be explicit, isolated, visibly marked unverified, and never override electrical safety. Back up saves before trading tests.

Frontend lists compatible candidates by default, with optional view of rejected devices and reasons. Exchange exact identity directly during handshake; keep ROM hashes out of public mDNS by default.
