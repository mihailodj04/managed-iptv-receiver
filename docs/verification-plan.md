# Verification plan (not executed)

The original design includes:

| Artifact | Count | Current status |
| --- | ---: | --- |
| Functional requirements | 110 | Specified |
| Requirement criteria | 332 | Specified |
| Test procedures | 269 | Planned; **0 executed** |

## Planned coverage areas

- Catalog validation, channel selection, RTSP/RTP sessions, PAT/PMT parsing.
- INFO/EPG, audio language selection, volume and mute.
- Recording start/stop, storage thresholds, finalization and incomplete files.
- Keyboard navigation, focus, library management and local playback.
- Error paths, asynchronous races, resource limits, startup/shutdown and performance.

Examples appearing in the PDF include **TC-001** (valid mixed catalog), **TC-087** (TV recording stop), **TC-261** (exclusive instance and provisioning), **TC-266** (UI response-time measurements) and **TC-267** (TV/radio tuning-time measurements).

### Important distinction

The presence of detailed procedures and acceptance thresholds is **not evidence that the software works**. The implementation, actual media/test fixtures, test execution logs and real measurements have not been produced.

See Chapter 9 of the [technical specification](SDTV1_M03_Tehnicka_specifikacija.pdf) for procedure examples, the planned test environment and traceability constraints.
