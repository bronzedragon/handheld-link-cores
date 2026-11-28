# Phase 1B — Gambatte patch-series audit

Status: five patch files retrieved and structurally reviewed; detailed function tracing and runtime verification remain pending. Source branch: feature/batocera-x86_64. Patch series targets upstream 4041d5a per patch metadata. No code imported.

## Source inventory
Directory: [Gambatte patches](https://github.com/bronzedragon/handheld-link-cores/tree/feature/batocera-x86_64/cores/gb-gambatte-link/patches).

| Patch | Blob SHA | Scope |
|---|---|---|
| 0001-netpacket-link-cable-with-timing-v4bw.patch | c7cd88448d343977590c871e3d1479733941768f | Serial, timing, lifecycle and core fixes |
| 0002-gbc-infrared-over-netplay-v5ir.patch | 844217f179e590db3af5c9ac49ebe5cf8681dd4f | IR port and virtual optical timing |
| 0003-reply-00-not-ff-to-unheard-byte-v5irh.patch | ac592a43c44e39650d67b7e84d65c118cd541177 | Connected unarmed response policy |
| 0004-hold-second-byte-to-next-frame-v5irh2.patch | 3393fe7f40d1a7f03a9548c0d0093768d444efdf | Frame-aware serial pacing |
| 0005-infrared-meet-before-led-and-pulse-tail-v5irh3.patch | 891912032270b8c54e1d6b9913f75c27b6a15cc9 | Pre-LED barrier and pulse tail policy |

## Boundaries and extraction map

| Existing interface | Destination |
|---|---|
| SerialIO::send/check | Gambatte adapter to GB serial engine; retain blocking legacy shim only |
| service/setClock/setArmed/lateCycles | Adapter scheduler and explicit emulated time; legacy pacing policy |
| irWrite/irRead/irTick | Gambatte adapter to separate IR engine |
| start/stop/connected/disconnected/receive/put | Legacy RetroArch transport and session adapter |
| loaded/stateLoaded/localReset/beforeRun/coldRestarted | Core lifecycle adapter; invalidate generations on reset/load |
| time_send/time_check/unarmed/guess_gap | Virtual-only serial timing policies |
| irTime/irReport/irFold/irReceive/irApply/irBarrier/irEnd | IR event engine and virtual synchronization policy |
| Memory::updateSerial partial shifts, GB::reset boot ROM fix | Retain in emulator core; never move to networking library |
| libretro callbacks, input refresh, notifications and options | Frontend adapter |

Legacy serial wire format is 25 bytes little endian: type(1), sequence(2), data(1), flags(1), gap(4), timestamp(8), own generation(4), peer generation(4). Legacy IR reports are 20 bytes, using a normalized 4194304 Hz timebase and barrier/LED/activity/read state. These formats are not NETLINK/1.0. Serial ring capacity constant 1024; distinguish capacity from usable slots. Preserve exact legacy semantics and inspect queue overflow/sequence wrap before claiming compatibility.

## Timing policy inventory

- Serial: gap prediction, half-frame startup allowance, bounded virtual timeline, late-cycle compensation, frame-aware second byte, unarmed peer and crossed requests. Keep 5 s response timeout, 40 ms wait, 20 s cold barrier and host-first arbitration in explicitly scoped legacy policy, not universal defaults.
- Patch 0003 changes selected connected/unarmed replies to 00 rather than FF. Keep distinct from disconnected/timeout status; verify against physical line behavior.
- IR: timestamped reports, virtual meeting barrier, 4096-unit virtual lag, long pulse tail, read-idle timeout; patch 0005 synchronizes before LED emission and limits pulse tail to sparsely sampled pulses. These are compatibility heuristics, not physical optics specifications.
- Normalize local cycles with explicit timebase and reset epoch; do not use platform-dependent unsigned long in the public ABI. Physical endpoints cannot be paused or rolled back.

## Proposed endpoint contract (draft)

Opaque per-endpoint handle; capability flags for protocol, internal/external clock, bit/byte granularity, pause support, timebase, prearm support and topology. Nonblocking operations: arm serial, begin serial, submit edge/sample, poll completion, cancel, emit IR state, receive IR event, service time, invalidate generation. Distinct status for pending, success, unarmed, disconnected, timeout, contention and cancellation. Core owns SB/SC/RP registers, interrupts and partial shifts. RFU will use distinct accessory command and radio session events, not serial byte API alone. Game compatibility admission gates all gameplay channels.

## Regression requirements

Capture legacy serial and IR frames, verify parser lengths and generation behavior, queue saturation, duplicate and late responses, sequence wrap, unarmed/crossed requests, partial SB reads, reset/boot-ROM behavior, next-frame pacing, IR first LED pulse and pulse-tail behavior. Reproduce Tetris and use disposable saves for Pokemon IR tests. Compare traces before/after extraction. No baseline was rerun in this audit.

## Remaining Phase 1B/1C

Inspect native NetSerial and full patched function bodies (including queue overflow, reset and clock conversion), pin and trace SameBoy, mGBA, TGB Dual, gpSP, VBA-M, then inspect physical bridge firmware. Verify licenses and source provenance before copying. Do not freeze ABI until capability matrix and representative trace fixtures are complete.
