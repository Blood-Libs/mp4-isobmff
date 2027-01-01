# `mp4_isobmff` (`Blood-Libs/mp4-isobmff`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mp4-isobmff/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mp4-isobmff/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mp4-isobmff@v0.1.0 --name mp4_isobmff`
> **Docs & Benchmarks:** [blood-libs.github.io/mp4-isobmff/](https://blood-libs.github.io/mp4-isobmff/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.048 ms | 0.144 ms | **Blood 2.98× faster** |
| WASM32 `Oz` gz | 28.8 KiB | 49.8 KiB | -42% |
| Native ELF / RSS | 224.7 KiB / 1912 KiB | 407.3 KiB / 2428 KiB | -45% ELF |
| LLVM Tests | 25/25 passed (1.60s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) binary parser, zero-copy sample table indexer, and muxer/writer for **ISO Base Media File Format** containers (**ISO/IEC 14496-12**, **ISO/IEC 14496-14**, **ISO/IEC 14496-15**, **ISO/IEC 23000-19 CMAF / fMP4**: `.mp4`, `.m4a`, `.m4v`, `.mov`).

- **Zero capabilities (`caps: []`), zero `unsafe`, zero external dependencies** (`std` only)
- **Zero-copy `mdat` slicing:** `Mp4Reader.parse` never copies audio/video payloads or clones `trak`/`traf` sample tables
- **Zero-allocation streaming:** both `BoxIter` (box framing) and `SampleIter` (O(1)-per-sample cursor) are verified with `@budget(max_heap_allocs: 0)`
- **Hardened against malformed input:** strict pre-allocation bounds checks against remaining box bytes (anti-OOM zip-bomb protection), `MAX_DEPTH = 32` container nesting guard, overflow-safe `stsc`/`stts`/`trun` arithmetic
- **Freestanding `wasm32-unknown-unknown` compatible** (`0` host imports), plus native LLVM and BIR VM

## Usage

Add to `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [Dep { name: "mp4_isobmff", caps: [] }]
    caps: []
}
```

### Parse & Read Samples Zero-Copy

```blood
namespace my_app

pub fn inspect_mp4(raw: [u8]) -> u64 fails { mp4_isobmff.Mp4Error } {
    let reader: mp4_isobmff.Mp4Reader = mp4_isobmff.Mp4Reader.parse(raw)?
    let total_bytes: u64 = 0u64

    let ti: u64 = 0u64
    while ti < reader.tracks.len() {
        let it: mp4_isobmff.SampleIter = reader.samples_at(ti)
        loop {
            let .Some(sample) = it.next(reader)? else { break }
            // `sample.bytes` borrows directly from `raw` (`mdat`) with 0 copies.
            total_bytes += sample.bytes.len()
        }
        ti += 1u64
    }
    total_bytes
}
```

### Write a Multi-Track `.mp4` with `Mp4Writer`

```blood
namespace my_app

pub fn create_demo_mp4() -> Vec<u8> fails { mp4_isobmff.Mp4Error } {
    let w: mp4_isobmff.Mp4Writer = mp4_isobmff.Mp4Writer.new(mp4_isobmff.Mp4Config.default())
    let vid: u32 = w.add_track(mp4_isobmff.TrackConfig {
        track_type: .Video,
        timescale: 90_000u32,
        language: mp4_isobmff.Iso639Lang.from_str("eng")?,
        media: .Avc {
            width: 1280u16,
            height: 720u16,
            sps: [0x67u8, 0x64u8, 0x00u8, 0x1Fu8],
            pps: [0x68u8, 0xEBu8, 0xE3u8],
        },
    })
    w.write_sample(vid, mp4_isobmff.SampleInput {
        duration: 3000u32,
        rendering_offset: 0i32,
        is_sync: true,
        bytes: [0x00u8, 0x00u8, 0x00u8, 0x02u8, 0x65u8, 0x88u8],
    })?
    w.finish()?
}
```

## Module Layout

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `Mp4Error` and `InvalidReason` |
| `types.blood` | `FourCC` (ASCII/UTF-8 display + all standard box/handler/brand/tag constants), `FixedPoint{U16,U8,I8}`, `Matrix3x3`, `Iso639Lang`, `TrackType`, `MediaType`, `AvcProfile`, `AudioObjectType` |
| `box_header.blood` | Zero-copy `@derive(Copy)` `Reader`, `BoxHeader` (32-bit, 64-bit `largesize`, `size == 0` EOF, 16B `uuid`), `FullBoxHeader`, `BoxIter`, anti-OOM bounds check |
| `boxes_movie.blood` | `FtypBox`, `MoovBox`, `MvhdBox` (v0/v1), `MvexBox`/`MehdBox`/`TrexBox`, `TrakBox`, `TkhdBox` (v0/v1), `EdtsBox`/`ElstBox` (v0/v1), `MdiaBox`, `MdhdBox` (v0/v1), `HdlrBox`, `MinfBox`, `VmhdBox`, `SmhdBox`, `DinfBox`/`DrefBox`/`UrlBox`, `UdtaBox`/`MetaBox`/`IlstBox`/`DataBox` |
| `boxes_stbl.blood` | `StblBox`, `StsdBox`, `Avc1Box`/`AvcCBox`, `Hev1Box` (`hev1`/`hvc1`)+`HvcCBox`, `Vp09Box`/`VpccBox`, `Av01Box`/`Av1CBox`, `Mp4aBox`/`EsdsBox` (MPEG-4 descriptors + `wave`), `OpusBox`/`DOpsBox`, `Tx3gBox`, `SttsBox`, `CttsBox` (v0/v1), `StscBox`, `StszBox`, `StcoBox`, `Co64Box`, `StssBox` |
| `boxes_fragment.blood` | `MoofBox`, `MfhdBox`, `TrafBox`, `TfhdBox` (all flags), `TfdtBox` (v0/v1), `TrunBox` (all flags) |
| `sample.blood` | `Mp4Reader.parse`, lightweight `Mp4Track`, random-access `read_sample`/`read_stbl_sample`/`read_fragment_sample`, O(1) zero-alloc `SampleIter` |
| `writer.blood` | `Mp4Writer`, `write_mp4`, `write_moof` |

## Parity vs Upstream (`alfg/mp4-rust` v0.14.0)

| Feature | `mp4 0.14.0` | `mp4_isobmff v0.1.0` |
|---|---|---|
| Box framing (`size`, `size == 1` 64-bit `largesize`, `size == 0` EOF, `uuid`) | Partial (`size == 0` breaks, no `uuid`) | Full (`BoxHeader` + zero-alloc `BoxIter`) |
| `ftyp`, `moov`/`mvhd` (v0/v1), `trak`/`tkhd` (v0/v1), `edts`/`elst` (v0/v1) | Yes | Yes (decode + encode) |
| `mdia`/`mdhd` (v0/v1 + ISO 639-2/T), `hdlr`, `minf`/`vmhd`/`smhd`/`dinf`/`dref`/`url ` | Yes | Yes (decode + encode) |
| `stsd`: `avc1`+`avcC`, `hev1`/`hvc1`+`hvcC`, `vp09`+`vpcC`, `av01`+`av1C`, `mp4a`+`esds`, `Opus`+`dOps`, `tx3g` | `avc1`, `hev1`, `vp09`, `mp4a`, `tx3g` | All 7 codec entries (including `hvc1`, `av01`/`av1C`, `Opus`/`dOps`) |
| `stts`, `ctts` (v0/v1), `stsc`, `stsz` (uniform + variable), `stco`, `co64`, `stss` | Yes | Yes (binary search `stsc`/`stss`, anti-OOM bounds) |
| `mvex` (`mehd` + multiple `trex`), `moof`/`mfhd`/`traf`/`tfhd`/`tfdt` (v0/v1)/`trun` (multiple per `traf`) | Single `trex`/`trun` | Full (multi-`trex`, multi-`trun`, ISO `sample_flags` sync) |
| `udta`/`meta` (ISO + headerless QTFF + out-of-order `hdlr`)/`ilst` (`©nam`, `©ART`, `©alb`, `©day`, `trkn`, `covr`, `desc`) | `©nam`, `©day`, `covr`, `desc` | All standard iTunes tags + raw preservation |
| Zero-copy `mdat` sample reads & O(1) `SampleIter` | Allocates `Vec<u8>` per sample, O(N) lookup | Zero-copy `[u8]` slice + O(1) zero-alloc `SampleIter` |
| Writer (`Mp4Writer`, `write_mp4`, `write_moof`) | `Mp4Writer` (`co64` only) | `Mp4Writer` (auto `stco`/`co64`), `write_mp4`, `write_moof` |

## Limitations & Scope

- Common Encryption (`cenc` / `sinf` / `pssh` / `senc`) and DASH segment index (`sidx`) boxes are skipped safely on read and reserved for a future release.
- `Mp4Writer` writes one sample per chunk (`stsc` single run) in `ftyp` + `mdat` + `moov` layout; box-level `write_mp4` supports faststart (`ftyp` + `moov` + `mdat`) and custom multi-run chunk layouts.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `alfg/mp4-rust`@35560e94 using identical fixtures, identical FNV-1a 64-bit output checksums (`12878282878826260532`), ABBA interleaving, and `5×` liveness gates. Full harness and all 134 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 126-mp4-isobmff Benchmark Workload (ISOBMFF / MP4 & fMP4 Container Parse + Sample Table Resolution)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.048 ms/call | 0.144 ms/call | **Blood 2.98× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1912 KiB | 2428 KiB | -21% |
| **Native ELF binary** (stripped release) | 224.7 KiB | 407.3 KiB | -45% |
| **Release build time** (cold) | 2.7s | 8.7s | 3.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.075 ms/call | 0.208 ms/call | **Blood 2.75× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 116.2 KiB / **36.2 KiB** | 150.6 KiB / 54.2 KiB | -33% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 80.1 KiB / **28.8 KiB** | 121.1 KiB / 49.8 KiB | -42% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=25 executed=25 passed=25 failed=0 skipped=0 refused=0` (1.60s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.98× faster natively** (`0.048 ms` vs `0.144 ms`) and **Blood is 2.75× faster in WASM32** (-42% `Oz` gz), with `0 unsafe`, `caps: []`, -45% native ELF, and -21% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream credits (`alfg/mp4-rust`, ISO/IEC 14496-12).
