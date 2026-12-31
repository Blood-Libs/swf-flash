# Changelog

All notable changes to `swf_flash` (`Blood-Libs/swf-flash`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Limits & Wire Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `SwfError`, anti-zip-bomb `SwfLimits`,
    zero-copy `ByteSpan`, checked `u64` arithmetic, little-endian readers/writers,
    NUL/length-prefixed SWF string readers, and `EncodedU32` (LEB128 1–5B) codec.
- **MSB-First Bitstream & SWF Primitives (`bits.blood`):**
  - Zero-allocation `@derive(Copy)` `BitReader` (32-bit bulk refill) and `BitWriter`
    with minimal bit-width calculators (`count_ubits`, `count_sbits`, `count_fbits`).
  - Complete `Fixed8`, `Fixed16`, `Color` (`RGB`/`RGBA`/`ARGB`), `Point`, `Rectangle`,
    `Matrix`, and `ColorTransform` (RGB & RGBA) codecs.
- **Pure-Blood Zlib / DEFLATE / Adler-32 (`zlib.blood`):**
  - Chunked Adler-32 checksum, full RFC 1951 DEFLATE inflate (`btype` 0/1/2) with
    anti-zip-bomb `max_out` enforcement, and LZ77 + fixed-Huffman Zlib compressor for `"CWS"`.
- **Container & Extended Header (`header.blood`):**
  - `"FWS"`/`"GFX"`, `"CWS"`/`"CFX"`, and `"ZWS"` header parsing, zero-alloc
    `parse_uncompressed_header` / `parse_uncompressed_header_ext`, `parse_zws_header_info`,
    and `decompress_swf` / `decompress_swf_with_limits`.
- **Display List & Vector Shapes (`place.blood`, `shape.blood`):**
  - Zero-alloc `PlaceObject 1..4` (all 8 filter types, 14 blend modes, `ClipActions` v5/v6+,
    Ruffle #7098 compatibility) and `RemoveObject 1..2`.
  - Zero-alloc `DefineShape 1..4` (`ShapeHeader`, `FillStyleIter`, `GradientStopIter`,
    `LineStyleIter`, `ShapeRecordIter` with mid-shape `NEW_STYLES` and extended style counts
    `>= 255`) plus owned `Shape` AST.
- **Tag Framing, Core Tags & Canonical Writer (`tags.blood`, `writer.blood`):**
  - Zero-alloc `RawTagIter`, parsers for control/metadata/sprite/script/asset/font/edit-text
    tags, recursive `SwfDocument` / `parse_swf` guarded by `MAX_SPRITE_DEPTH`, and canonical
    `SwfWriter` / `TagBuffer` emitting `"FWS"` and `"CWS"` streams readable by Ruffle `swf 0.5.0`.
- **Verification Suite (`swf_tests.blood`, `shape_place_tests.blood`, `property_tests.blood`):**
  - 32 BIR VM tests covering upstream Ruffle vectors, dynamic-Huffman Zlib interop,
    `@budget(max_heap_allocs: 0)` proofs across the full `"FWS"` fast path, `std.Tape`
    property round-trips, and zero-trap fuzzing.
