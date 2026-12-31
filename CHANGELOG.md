# Changelog

## 0.1.0 — 2026-12-31

Initial pure Blood (`v0.0.26`) release of `mp4_isobmff` (`caps: []`, `0 unsafe`, `0` external dependencies, freestanding `wasm32-unknown-unknown` compatible).

- **Box framing & primitives (`types.blood`, `box_header.blood`, `error.blood`):**
  - `FourCC` with printable ASCII/UTF-8 display and constants for all standard ISOBMFF boxes, handlers, brands, and iTunes metadata tags.
  - `FixedPointU16`, `FixedPointU8`, `FixedPointI8`, `Matrix3x3`, `Iso639Lang` (3× 5-bit packed ASCII), `TrackType`, `MediaType`, `AvcProfile`, `AudioObjectType`.
  - Zero-copy `@derive(Copy)` big-endian `Reader`, `BoxHeader` (`size`, 64-bit `largesize`, `size == 0` EOF-sized, 16-byte `uuid` usertype), `FullBoxHeader`, `MAX_DEPTH = 32` guard, anti-OOM pre-allocation table bounds checks, and zero-allocation `BoxIter`.
- **Movie, track, codec, sample table, metadata, and fragment codecs (`boxes_movie.blood`, `boxes_stbl.blood`, `boxes_fragment.blood`):**
  - Full decode and encode for `ftyp`, `moov`/`mvhd` (v0/v1), `mvex`/`mehd`/`trex`, `trak`/`tkhd` (v0/v1), `edts`/`elst` (v0/v1), `mdia`/`mdhd` (v0/v1)/`hdlr`, `minf`/`vmhd`/`smhd`/`dinf`/`dref`/`url `, `udta`/`meta` (ISO FullBox + headerless QuickTime + out-of-order `hdlr`)/`ilst`/`data` (`©nam`, `©ART`, `©alb`, `©day`, `trkn`, `covr`, `desc`).
  - Complete `stbl`: `stsd` (`avc1`+`avcC`, `hev1`/`hvc1`+`hvcC`, `vp09`+`vpcC`, `av01`+`av1C`, `mp4a`+`esds` including extended AOT and `wave`, `Opus`+`dOps`, `tx3g`), `stts`, `ctts` (v0/v1), `stsc` (with overflow-safe `first_sample` indexing), `stsz` (uniform and variable), `stco`, `co64`, `stss`.
  - Full fMP4 / CMAF fragments: `moof`, `mfhd`, `traf`, `tfhd` (all flags), `tfdt` (v0/v1), `trun` (all flags).
- **Zero-copy reader & writer (`sample.blood`, `writer.blood`):**
  - `Mp4Reader.parse` with zero-copy `mdat` spans, non-cloning `Mp4Track` index, random-access `read_sample`/`read_stbl_sample`/`read_fragment_sample`, and O(1)-per-sample zero-allocation `SampleIter`.
  - `Mp4Writer` (auto `stco`/`co64`), `write_mp4`, and `write_moof`.
- **Verification suite:**
  - 25 tests across `box_header_tests.blood`, `boxes_tests.blood`, `reader_writer_tests.blood`, and `property_tests.blood`, including `@budget(max_heap_allocs: 0)` proofs for `BoxIter` and `SampleIter`, `std.Tape` property round-trip & fuzz tests, anti-OOM zip-bomb tests, and depth/truncation sweeps.
