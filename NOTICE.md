# NOTICE

`mp4_isobmff` (`Blood-Libs/mp4-isobmff`) is an independent, clean-room pure Blood
implementation of the ISO Base Media File Format (ISOBMFF: `.mp4`, `.m4a`, `.m4v`,
`.mov`, fMP4/CMAF) binary container parser, sample table indexer, and writer.

## Upstream Reference & Specifications Studied

- **Project:** `mp4-rust` (`alfg/mp4-rust`)
- **Repository:** <https://github.com/alfg/mp4-rust>
- **Commit SHA studied:** `35560e94f5e871a2b2d88bfe964013b39af131e8` (v0.14.0)
- **Original Copyright:** Copyright (c) 2020 Alfred Gutierrez
- **Original License:** MIT License
- **International Standards:**
  - ISO/IEC 14496-12 — ISO Base Media File Format (ISOBMFF)
  - ISO/IEC 14496-14 — MP4 File Format (AVC/H.264, AAC `esds` descriptors)
  - ISO/IEC 14496-15 — Carriage of NAL Unit Structured Video (`avcC`, `hvcC`)
  - ISO/IEC 14496-17 — Streaming Text Format (`tx3g`)
  - ISO/IEC 23000-19 — Common Media Application Format (CMAF / fMP4)

This repository contains no code copied verbatim from `alfg/mp4-rust`; all Blood
source files are original implementations written to conform with ISO/IEC 14496-12
and interoperate cleanly with `mp4 0.14.0`, licensed under the MIT License (see
`LICENSE`).
