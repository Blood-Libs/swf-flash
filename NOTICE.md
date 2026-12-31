# NOTICE

`swf_flash` (`Blood-Libs/swf-flash`) is an independent, clean-room pure Blood
implementation of the Adobe SWF (v1–v19) binary container, MSB-first bitstream
primitives, pure-Blood RFC 1950/1951 Zlib/DEFLATE + Adler-32 codec,
zero-allocation tag/shape/display-list/sprite readers, and canonical `"FWS"` /
`"CWS"` SWF writer.

## Upstream Reference Studied

- **Project:** `ruffle-rs/ruffle` (crate `swf` `0.5.0`)
  - **Repository:** <https://github.com/ruffle-rs/ruffle>
  - **Commit SHA studied:** `dbc35ddbb30d7435cc85aa5f6bea50b1374b2975` (published crates.io archive `swf 0.5.0`, path `swf/`)
  - **Original Authors:** Ruffle LLC (`<ruffle@ruffle.rs>`) and Ruffle contributors
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0`

## Specifications Implemented

- **Adobe SWF File Format Specification Version 19:**
  - Container signatures (`FWS`/`GFX` uncompressed, `CWS`/`CFX` Zlib, `ZWS` LZMA header),
    SWF header (`RECT` stage bounds, `Fixed8` frame rate, frame count)
  - MSB-first bit-packed primitives (`UB[n]`, `SB[n]`, `FB[n]`, `RECT`, `MATRIX`,
    `CXFORM`/`CXFORMWITHALPHA`, `RGB`/`RGBA`/`ARGB`, `EncodedU32`)
  - Short (2-byte) and extended (6-byte) `RECORDHEADER` tag framing
  - Control & metadata tags: `End (0)`, `ShowFrame (1)`, `SetBackgroundColor (9)`,
    `Protect (24)`, `FrameLabel (43)`, `ExportAssets (56)`, `ScriptLimits (65)`,
    `SetTabIndex (66)`, `FileAttributes (69)`, `SymbolClass (76)`, `Metadata (77)`,
    `DefineSceneAndFrameLabelData (86)`
  - Display list tags: `PlaceObject (4)`, `PlaceObject2 (26)`, `PlaceObject3 (70)`,
    `PlaceObject4 (94)` (all 8 filter types, 14 blend modes, `ClipActions`),
    `RemoveObject (5)`, `RemoveObject2 (28)`
  - Vector shapes & sprites: `DefineShape (2)`, `DefineShape2 (22)`, `DefineShape3 (32)`,
    `DefineShape4 (83)` (`FillStyle` solid/linear/radial/focal/bitmap, `LineStyle`/`LineStyle2`,
    `ShapeRecord` `StyleChange`/`NEW_STYLES`/`StraightEdge`/`CurvedEdge`, extended style counts),
    `DefineSprite (39)`
  - Scripts & assets: `DoAction (12)`, `DoInitAction (59)`, `DoABC (72)`, `DoABC2 (82)`,
    `DefineBits (6)`, `DefineBitsLossless (20)` / `DefineBitsLossless2 (36)`,
    `DefineSound (14)`, `DefineFontInfo (13)` / `DefineFontInfo2 (62)`, `DefineEditText (37)`
- **IETF RFC 1950 (ZLIB Compressed Data Format Specification v3.3) & RFC 1951 (DEFLATE v1.3):**
  - Chunked Adler-32 checksum, stored (`btype=0`), fixed Huffman (`btype=1`), and dynamic
    Huffman (`btype=2`) decompression, plus LZ77 + fixed Huffman compression.

This repository contains no code or binary fixtures copied from any upstream repository; all
Blood source files are original clean-room implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
