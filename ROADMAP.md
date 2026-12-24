# Implementation roadmap

This is a **plan**, not completed work. The technical specification is the design baseline; changes required by real-world testing should be documented explicitly.

## Phase 0 — Baseline and feasibility
- [ ] Decide target Linux distribution, compiler, Qt and GStreamer versions.
- [ ] Confirm required GStreamer plugins, decoders, outputs, and TS parsing capabilities.
- [ ] Select reproducible test streams and define a legal way to use them.
- [ ] Choose and document a reproducible build system (e.g. CMake).

## Phase 1 — Minimal media prototype
- [ ] Create the native C++/Qt project skeleton.
- [ ] Play a local MPEG-TS file using GStreamer.
- [ ] Expose clear playback states and errors in the UI.
- [ ] Exercise TV and radio (audio-only) handling on known test content.

## Phase 2 — Metadata and live reception
- [ ] Implement a REST catalog client and validate service records.
- [ ] Implement channel-list navigation and numeric entry.
- [ ] Integrate RTSP control and RTP/UDP reception using a test endpoint.
- [ ] Extract and validate PAT/PMT information from received MPEG-TS.
- [ ] Confirm playback start from actual media output, not RTSP PLAY alone.
- [ ] Add INFO, EPG, volume/mute, and audio-component selection.

## Phase 3 — Recording and library
- [ ] Implement the single-active-recording policy.
- [ ] Record original TS data to `.ts.part` and finalize safely as `.ts`.
- [ ] Implement storage thresholds, metadata, and incomplete-recording handling.
- [ ] Implement local playback and confirmed deletion of recordings.

## Phase 4 — Concurrency, faults, and validation
- [ ] Implement shared live/recording session handling and two-session limit.
- [ ] Add timeouts, stale-response protection, watchdogs, and shutdown handling.
- [ ] Turn the existing planned test catalog into runnable tests and measured results.
- [ ] Document deviations, performance, screenshots, and a demonstration.

**Reminder:** The original verification catalog has 269 planned procedures; current executed count: **0**.
