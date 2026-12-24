# Managed IPTV Receiver (SDTV1-M03)

**Status: technical design and verification planning — implementation not started.**

A design-stage project for a Linux-based **Managed IPTV receiver** supporting live TV and radio, multiple audio tracks, an electronic program guide (EPG), manual recording, and local playback of recordings.

Originally developed as an individual technical-specification project for the *Software in Digital Television* course at the Faculty of Technical Sciences, University of Novi Sad (2026). The next goal is to turn the specification into a working prototype.

## System overview

![Logical system architecture and module communication](docs/diagrams/architecture-overview.png)

The receiver is the system under design. An external production server supplies media; an external OTT middleware REST server supplies the service catalog and EPG. Neither external server is implemented in this repository.

### Planned capabilities

- Browse and switch between TV and radio services, including numeric channel selection.
- Request live streams over RTSP and receive MPEG-TS carried over RTP/UDP.
- Inspect PAT/PMT from the received transport stream to identify program components.
- View EPG information and select available TV audio tracks/languages.
- Start/stop manual recordings; distinguish incomplete `.ts.part` files from finalized `.ts` files.
- Browse, play, pause, resume, and delete local recordings with confirmation.
- Support one active recording while watching a different live service or a previously saved local recording, subject to designed resource limits.

### Proposed technology stack

| Layer | Planned technology / responsibility |
| --- | --- |
| Application | C++ and Qt user interface |
| Middleware | Service catalog, session management, media player, recording management, library |
| Platform | Linux, GStreamer for media and TS/PSI operations, libcurl for HTTP |
| Networking | RTSP control, RTP/UDP MPEG-TS, HTTP/JSON metadata |
| Storage | Local MPEG-TS recordings and associated metadata |

These are design decisions, **not claims of verified interoperability or performance**.

## Documentation

- [Technical specification — public edition (PDF, Serbian, 93 pages)](docs/SDTV1_M03_Tehnicka_specifikacija.pdf)
- [Architecture overview](docs/design-overview.md)
- [Verification plan and current status](docs/verification-plan.md)
- [Diagrams](docs/diagrams/README.md)
- [Implementation roadmap](ROADMAP.md)

## Verification status

The documentation defines **110 functional requirements**, **332 requirement criteria**, and **269 planned test procedures**. **No test procedures have been executed**, and the receiver itself has not yet been implemented. Target performance and hardware requirements are design assumptions awaiting qualification.

## Current limitations

- There is no buildable application yet; no installation or running instructions are available.
- External production and REST server compatibility has not been verified.
- The public PDF is a portfolio edition: its course-supplied reference architecture figure has been replaced by an original project diagram and the student index number is omitted. The original submitted document is not modified.
- The repository does not provide permission to redistribute any third-party/course materials; review rights for any future additions.
- This repository intentionally does not include development history, raw lecture transcripts, previous submission archives, or unverified test evidence.

## Future development

See [ROADMAP.md](ROADMAP.md). The first practical objective is a small, testable local MPEG-TS playback prototype before implementing the full set of interfaces and concurrency rules.

## License

A license has not yet been selected. Licensing of future original source code and redistribution of academic/third-party documentation should be considered separately.
