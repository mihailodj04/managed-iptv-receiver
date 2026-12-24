# Design overview

The project specifies a **Managed IPTV receiver**, not a media-delivery server. Its technical profile separates three flows:

1. **Metadata:** the receiver requests a TV/radio service catalog and EPG via HTTP/JSON from an external OTT middleware REST service.
2. **Control:** a UI action reaches a controller, which coordinates session and recording managers. RTSP is the proposed control protocol for on-demand media delivery.
3. **Media:** RTP/UDP packets carry MPEG-TS, which is parsed for PAT/PMT and delivered to playback and, when requested, recording branches.

![System context](diagrams/system-context.svg)

## Main logical layers

- **Applications:** keyboard-driven Live TV/Radio UI, library, and local player.
- **Middleware / AL:** DTV Service Controller, Catalog and EPG Managers, Session Manager, Program Info Manager, Media Player, Recording Manager, and Recording Library Manager.
- **Platform / PAL:** HTTP, RTSP, media, PSI, A/V, recording, storage and local TS source adapters.
- **Drivers / HAL:** existing Linux drivers and system I/O; no RF tuner or CAS is included in this project.

![Middleware components](diagrams/middleware-components.svg)

## Key design boundaries

- One live playback output path and one active recording writer.
- At most two simultaneous incoming RTP deliveries in the proposed design.
- Playing or deleting a local recording must not unnecessarily interrupt an independent ongoing recording.
- Recording success is reported only after confirmed media writing and finalization.
- `.ts.part` indicates an incomplete/not-yet-finalized recording; `.ts` identifies a finalized file.

This page summarizes the [full specification](SDTV1_M03_Tehnicka_specifikacija.pdf); it does not replace it. External contracts and platform/SDK assumptions still require validation.
