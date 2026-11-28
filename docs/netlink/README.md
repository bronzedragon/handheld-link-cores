# Unified NetLink — design proposal

Status: draft, 2026-11-27. This is a design baseline, not an implementation or compatibility guarantee.

NetLink provides a common link-peripheral interface for independent emulator instances and original handheld consoles connected through USB or network bridges. Initial scope is GB/GBC two-player serial; GBA and other modes are extensions. No ROM modifications are intended.

- [Link generations and implementation map](link-generations.md)
- [Gambatte patch-series audit](gambatte-audit.md)
- [Cross-core implementation audit](core-audit.md)
- [Architecture and repository layout](architecture.md)
- [NETLINK/1.0 protocol](protocol.md)
- [Game identification and compatibility](game-compatibility.md)
- [Physical bridge](physical-bridge.md)
- [Implementation roadmap and tests](roadmap.md)

Preserve the existing Gambatte netpacket backend and Batocera feature branch as regression references. New protocol interoperability is not established until tested. NetLink is independent of conventional synchronized netplay and should not assume identical ROM images.

References: [Pan Docs serial](https://gbdev.io/pandocs/Serial_Data_Transfer_(Link_Cable).html), [SameBoy](https://github.com/LIJI32/SameBoy), [mGBA](https://github.com/mgba-emu/mgba), [handheld-link-cores upstream](https://github.com/Squirbie/handheld-link-cores), [Pico SDK](https://github.com/raspberrypi/pico-sdk). Review per-core licenses before extracting code or selecting a library license.
