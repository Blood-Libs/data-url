# Changelog

All notable changes to `data_url` (`Blood-Libs/data-url`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Errors (`types.blood`):** `DataUrlError` (`NotADataUrl`, `NoComma`),
  `MimeParsingError`, `InvalidBase64` / `InvalidBase64Kind` (`UnexpectedSymbol`,
  `AlphabetSymbolAfterPadding`, `LoneAlphabetSymbol`, `Padding`), `BufferTooSmall`,
  `Span`, `Mime`, `MimeParam`, `MimeView`, `MimeParamSpan`, `MimeParamCursor`,
  56-byte cache-line `DataUrlView` (`@derive(Copy)`), `DecodeReport`,
  `FragmentIdentifier`, and owned `DataUrl`.
- **WHATWG MIME Sniffing Parser & Serializer (`mime.blood`):** zero-allocation
  `parse_mime_view` / `parse_mime_view_range`, O(1) bloom-filtered first-wins
  `MimeParamCursor`, `Mime.parse` / `parse_mime` / `parse_mime_bytes`, quoted-string
  `\` unescaping across semicolons, UTF-8 Latin-1 quoted-string token validation,
  and canonical WHATWG serialization (`format_into`, `to_string`).
- **SIMD `forgiving-base64` Engine (`base64.blood`):** AVX2/WASM-SIMD128 32-byte and
  16-byte Muła-Lemire validation and unpacking fast paths, 256-byte single-load LUT,
  streaming `Base64Decoder`, zero-allocation `forgiving_base64_decode_into`, owned
  `forgiving_base64_decode`, and fused 1-pass `decode_data_url_base64_into` composing
  percent-decoding + `#fragment` stopping + forgiving-base64.
- **WHATWG Fetch `data:` URL Processor (`data_url.blood`):** zero-allocation
  `process_bytes` / `process_bytes_range`, SIMD nibble-scanned `decode_data_url_percent_into`,
  `decode_body_into`, `encode_fragment_into`, zero-copy MIME slice accessors, and owned
  `DataUrl.process`, `decode_to_vec`, `decode_with_fragment`, and streaming `decode`.
- **`data:` URL Encoders (`encode.blood`):** zero-allocation `encode_data_url_base64_into`
  and `encode_data_url_percent_into`, plus owned `encode_data_url_base64`,
  `encode_data_url_base64_with_fragment`, `encode_data_url_percent`, and
  `encode_data_url_percent_with_fragment`.
- **Verification Suite:** 81 tests across `data_url_tests.blood` and
  `budget_property_tests.blood` porting 100% of WPT `data-urls.json` (78 cases),
  `base64.json` (80 cases), `mime-types.json` (93 cases), and all 256 Latin-1 code points
  of `generated-mime-types.json` (881 cases), plus 6 `@budget(max_heap_allocs: 0)` proofs,
  5 `std.Tape` property tests, and 3 zero-trap fuzz suites.
