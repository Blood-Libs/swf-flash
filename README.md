# `swf_flash` — Pure Blood Adobe SWF (v1–v19) Container, Bitstream, Tag Codec & Writer

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/swf-flash@v0.1.0 --name swf_flash` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room Adobe **SWF (v1–v19)** binary container codec, MSB-first bitstream
engine, pure-Blood RFC 1950/1951 Zlib/DEFLATE + Adler-32 codec, zero-allocation
tag/shape/display-list/sprite streaming readers, and canonical `"FWS"`/`"CWS"`
writer in pure **Blood `v0.0.26`**, inspired by `ruffle-rs/ruffle` (`swf 0.5.0`)
and the **Adobe SWF File Format Specification v19**.

Supported features:

- **Container & Compression (`header.blood`, `zlib.blood`):**
  - `"FWS"` / `"GFX"` (Uncompressed): **zero-copy, zero-allocation** fast path via
    `parse_uncompressed_header` and `parse_uncompressed_header_ext`.
  - `"CWS"` / `"CFX"` (Zlib RFC 1950): 100% pure-Blood RFC 1951 DEFLATE inflate
    (stored `btype=0`, fixed Huffman `btype=1`, dynamic Huffman `btype=2`), chunked
    Adler-32 verification, and LZ77 + fixed Huffman Zlib compression for writing `"CWS"`.
  - `"ZWS"` (LZMA): prefix, `compressed_len`, and 5-byte LZMA properties parsed and
    validated against anti-zip-bomb `SwfLimits` (`parse_zws_header_info`), reporting
    `SwfError.UnsupportedCompression` explicitly during decompression.
- **MSB-First Bitstream & SWF Primitives (`bits.blood`):**
  - Zero-allocation `@derive(Copy)` `BitReader` with 32-bit bulk refill: `read_bool`,
    `read_ubits`, `read_sbits` (32-bit sign extension), `read_fbits` (`Fixed16` 16.16),
    `read_sbits_fixed8` (`Fixed8` 8.8), and `align_byte`.
  - Canonical `BitWriter` with minimal `NBits` calculation (`count_ubits`, `count_sbits`,
    `count_fbits`), `Rectangle` (Twips), `Matrix`, `ColorTransform` (RGB & RGBA),
    `Color` (`RGB`, `RGBA`, `ARGB`), `Fixed8`, `Fixed16`, and `EncodedU32` (LEB128 1–5B).
- **Zero-Alloc Tag Stream & Core Tags (`tags.blood`, `place.blood`, `shape.blood`):**
  - `@derive(Copy)` `RawTagIter` over short (2B) and extended (6B) `RECORDHEADER`s.
  - Control & Metadata: `End (0)`, `ShowFrame (1)`, `SetBackgroundColor (9)`,
    `Protect (24)`, `FrameLabel (43)` (normal & anchor), `ExportAssets (56)`,
    `ScriptLimits (65)`, `SetTabIndex (66)`, `FileAttributes (69)`, `SymbolClass (76)`,
    `Metadata (77)`, `DefineSceneAndFrameLabelData (86)`.
  - Display List (`place.blood`): `PlaceObject (4)`, `PlaceObject2 (26)`,
    `PlaceObject3 (70)`, `PlaceObject4 (94)` (`Place`/`Modify`/`Replace`, `Matrix`,
    `ColorTransform`, `ratio`, `name`, `clip_depth`, `class_name`, `BlendMode`,
    `is_bitmap_cached` including Ruffle #7098 compatibility, `is_visible`,
    `background_color`, all 8 filter types via zero-alloc `FilterIter`, and `ClipActions`
    v5/v6+ via `ClipActionIter`), plus `RemoveObject (5)` / `RemoveObject2 (28)`.
  - Vector Shapes & Sprites (`shape.blood`): `DefineShape (2)`, `DefineShape2 (22)`,
    `DefineShape3 (32)`, `DefineShape4 (83)` with zero-alloc `parse_shape_header`,
    `FillStyleIter` (solid, linear/radial/focal gradient + `GradientStopIter`, bitmap),
    `LineStyleIter` (`LineStyle1` & `LineStyle2` caps/joins/miter/stroke fill),
    `ShapeRecordIter` (`StyleChange`, mid-shape `NEW_STYLES`, `StraightEdge` H/V/diagonal,
    `CurvedEdge`), extended style counts (`>= 255`), and `DefineSprite (39)` with
    recursive parsing bounded by `SwfLimits.max_sprite_depth`.
  - Scripts & Assets: `DoAction (12)`, `DoInitAction (59)`, `DoABC (72)`, `DoABC2 (82)`,
    `DefineBits (6)`, `DefineBitsLossless (20)` / `DefineBitsLossless2 (36)`,
    `DefineSound (14)`, `DefineFontInfo (13)` / `DefineFontInfo2 (62)`, `DefineEditText (37)`.
- **Canonical SWF Writer (`writer.blood`):**
  - `SwfWriter` & `TagBuffer` emitting `"FWS"` and `"CWS"` streams with automatic
    minimal bit-widths, short/long `RECORDHEADER`, backpatched `uncompressed_len`,
    and trailing `End` tag — 100% readable by upstream Ruffle `swf 0.5.0`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only), zero disk/network I/O — runs identically on native LLVM,
  BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation fast path:** `parse_uncompressed_header`,
  `parse_uncompressed_header_ext`, `RawTagIter`, `parse_set_background_color`,
  `parse_file_attributes`, `parse_frame_label`, `parse_place_object2/3`, `FilterIter`,
  `parse_remove_object2`, `parse_shape_header`, `FillStyleIter`, `GradientStopIter`,
  `LineStyleIter`, `ShapeRecordIter`, and `parse_sprite_header` execute with **0 heap
  allocations** — proven by `@budget(max_heap_allocs: 0)` unit tests and across the full
  221.52 KiB / 6,878-tag / 9,600-edge benchmark fixture in the Blood BIR VM.
- **Hardened & fuzz-tested:** Anti-zip-bomb `SwfLimits`, checked bounds/arithmetic,
  `MAX_SPRITE_DEPTH` recursion guards, and zero-trap fuzzing over arbitrary and mutated inputs.

## Installation

Add `swf_flash` to your `package.blood`:

```blood
Package {
    name: "my_flash_pipeline"
    src: "."
    deps: [
        Dep { name: "swf_flash", git: "https://github.com/Blood-Libs/swf-flash", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Uncompressed (`"FWS"`) Scanning

```blood
let ext: swf_flash.SwfHeaderExt = swf_flash.parse_uncompressed_header_ext(fws_bytes)?
let it: swf_flash.RawTagIter = swf_flash.RawTagIter.from_header(ext.header)
loop {
    let .Some(rt) = it.next(fws_bytes)? else { break }
    let payload: [u8] = rt.payload(fws_bytes)
    if rt.code == swf_flash.TAG_DEFINE_SHAPE4 {
        let sh: swf_flash.ShapeHeader = swf_flash.parse_shape_header(payload, 4u8, ext.header.version)?
        let rit: swf_flash.ShapeRecordIter = swf_flash.ShapeRecordIter.from_header(sh, payload.len(), ext.header.version)
        loop {
            let .Some(rec) = rit.next(payload)? else { break }
            let _ = rec
        }
    }
}
```

### Reading & Writing Compressed (`"CWS"`) SWF Files

```blood
let w: swf_flash.SwfWriter = swf_flash.SwfWriter.new(
    .Zlib,
    19u8,
    swf_flash.Rectangle.from_pixels(0i32, 800i32, 0i32, 600i32),
    swf_flash.Fixed8.from_int(60i16),
    1u16,
)?
w.tags.write_file_attributes(swf_flash.FileAttributes.from_bits_truncate(swf_flash.FILE_ATTR_IS_ACTION_SCRIPT_3))?
w.tags.write_set_background_color(swf_flash.Color.rgb(18u8, 26u8, 40u8))?
w.tags.write_show_frame()?
let cws_bytes: Vec<u8> = w.finish()?

let doc: swf_flash.SwfDocument = swf_flash.parse_swf(cws_bytes.view_of())?
assert doc.header.header.version == 19u8
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `SwfError`, anti-zip-bomb `SwfLimits`, `ByteSpan`, checked math, LE & `EncodedU32` helpers |
| `bits.blood` | `BitReader` (32-bit bulk refill), `BitWriter`, `Fixed8`, `Fixed16`, `Color`, `Rectangle`, `Matrix`, `ColorTransform` |
| `zlib.blood` | Pure-Blood RFC 1950/1951 Zlib/DEFLATE inflate (`btype` 0/1/2), chunked Adler-32, and LZ77 + fixed-Huffman Zlib compressor |
| `header.blood` | `"FWS"`/`"CWS"`/`"ZWS"` prefix & header parsers, zero-alloc `parse_uncompressed_header[_ext]`, `decompress_swf[_with_limits]` |
| `place.blood` | Zero-alloc `PlaceObject 1..4`, `RemoveObject 1..2`, 14 `BlendMode`s, all 8 filter decoders (`FilterIter`), and `ClipActionIter` |
| `shape.blood` | Zero-alloc `DefineShape 1..4` (`ShapeHeader`, `FillStyleIter`, `GradientStopIter`, `LineStyleIter`, `ShapeRecordIter` + `NEW_STYLES`) and owned `Shape` AST |
| `tags.blood` | Zero-alloc `RawTagIter`, control/metadata/sprite/script/asset/font/edit-text tag parsers, and owned `SwfDocument` / `parse_swf` |
| `writer.blood` | Canonical `SwfWriter` & `TagBuffer` emitting `"FWS"` and `"CWS"` SWF streams compatible with Ruffle `swf 0.5.0` |
| `swf_tests.blood` | Upstream Ruffle bit/fixed/rect/matrix/cxform/EncodedU32 vectors, dynamic-Huffman Zlib interop, FWS/CWS/ZWS headers, limits, and core tags |
| `shape_place_tests.blood` | `DefineShape 1..4`, extended style counts (`>= 255`), `LineStyle2`, `PlaceObject 1..4`, Ruffle #7098, filters, and `ClipActions` |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs across the full FWS fast path, `std.Tape` round-trip properties, and zero-trap fuzzers |

## Feature Parity vs Upstream (`ruffle-rs/ruffle` `swf 0.5.0`)

| Feature | Status | Notes |
|---|---|---|
| `"FWS"` / `"GFX"` Uncompressed Container | Full + Zero-Alloc | Direct zero-copy `parse_uncompressed_header` + `RawTagIter` with 0 heap allocations |
| `"CWS"` / `"CFX"` Zlib Container | Full (Pure Blood) | Pure-Blood RFC 1950/1951 Zlib/DEFLATE + Adler-32 both read and write (no `flate2`/C dep) |
| `"ZWS"` LZMA Container | Header + Limits | Parses `ZwsHeaderInfo` & enforces `SwfLimits`; returns `UnsupportedCompression` on decompress |
| Bitstream & SWF Primitives (`RECT`, `MATRIX`, `CXFORM`, `Fixed8/16`, `EncodedU32`) | Full | Bit-identical to `swf 0.5.0`, zero-alloc readers + minimal-width writers |
| Control & Metadata Tags (`FileAttributes`, `SetBackgroundColor`, `Metadata`, `Protect`, `ScriptLimits`, `SetTabIndex`, `FrameLabel`, `ExportAssets`, `SymbolClass`, `DefineSceneAndFrameLabelData`) | Full | Zero-alloc view parsers + owned `SwfTag` + `SwfWriter` |
| Display List (`PlaceObject 1..4`, `RemoveObject 1..2`, Filters 0..7, `BlendMode`, `ClipActions`) | Full | Zero-alloc `PlaceObjectView` / `FilterIter` / `ClipActionIter`, including Ruffle #7098 |
| Vector Shapes (`DefineShape 1..4`, all `FillStyle`s, `LineStyle1/2`, `ShapeRecord` + `NEW_STYLES`) | Full | Zero-alloc streaming iterators + owned `Shape` AST + canonical writer |
| `DefineSprite` Nested Timelines | Full | Zero-alloc `SpriteHeader` + `RawTagIter`, recursive `parse_swf` guarded by `max_sprite_depth` |
| Scripts & Assets (`DoAction`, `DoInitAction`, `DoABC`, `DoABC2`, `DefineBits`, `DefineBitsLossless 1..2`, `DefineSound`, `DefineFontInfo 1..2`, `DefineEditText`) | Full | Typed parsers + writers; other tags preserved losslessly as `SwfTag.Unknown` |
| AVM1/AVM2 Bytecode Disassemblers, `DefineMorphShape`, `DefineButton`, `DefineFont 1..4`, `DefineText`, `SWZ` ASN.1 | Phase 2 | Preserved losslessly via `RawTagIter` / `SwfTag.Unknown` |

## Known Limitations
- `"ZWS"` (LZMA) decompression is not implemented in `v0.1.0`; `parse_zws_header_info` inspects the header and enforces `SwfLimits`, while `decompress_swf` returns `SwfError.UnsupportedCompression`.
- ActionScript 1/2 (`avm1`) and ActionScript 3 (`avm2`) bytecode instruction decoders and legacy button/morph/glyph-outline tag bodies (`DefineButton`, `DefineMorphShape`, `DefineFont1..4`, `DefineText`) are deferred to a future release (preserved as raw payloads).

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions and specifications.
