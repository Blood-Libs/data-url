# NOTICE

`data_url` (`Blood-Libs/data-url`) is an independent, clean-room pure Blood
implementation of the WHATWG Fetch Standard `data:` URL processor, WHATWG MIME
Sniffing parser/serializer, and WHATWG Infra `forgiving-base64` decoder.

## Upstream Reference Studied

- **Project:** `servo/rust-url` (crate `data-url` `0.3.2`, 94.9M+ downloads on crates.io)
  - **Repository:** <https://github.com/servo/rust-url> (`data-url/` workspace crate)
  - **Crates.io `data-url 0.3.2` VCS SHA (`.cargo_vcs_info.json`):** `91377f48bf35011d042aa5abef9e7f2a0a625aaa`
  - **Original Authors / Copyright:** Simon Sapin (`<simon.sapin@exyr.org>`), The `rust-url` developers (Copyright (c) 2013–2025)
  - **Original License:** Dual-licensed under MIT OR Apache License, Version 2.0 (`MIT OR Apache-2.0`)
- **Specifications & Test Suites Studied:**
  - WHATWG Fetch Standard — `data:` URL processor (<https://fetch.spec.whatwg.org/#data-urls>)
  - WHATWG MIME Sniffing Standard — parsing & serializing a MIME type (<https://mimesniff.spec.whatwg.org/#mime-type-representation>)
  - WHATWG Infra Standard — `forgiving-base64` decode (<https://infra.spec.whatwg.org/#forgiving-base64-decode>)
  - WHATWG URL Standard — C0 control & fragment percent-encode sets (<https://url.spec.whatwg.org/>)
  - Web Platform Tests (`data-urls.json`, `base64.json`, `mime-types.json`, `generated-mime-types.json`) bundled with `data-url 0.3.2`

## Semantics Implemented & Subtle Parity Notes

- **`data:` URL processing (`data_url.blood`):** exact `pretend_parse_data_url` scheme
  matching (trimming leading/trailing `0x00..=0x20`, stripping ASCII `\t\n\r` inside `data:`),
  first-comma-before-`#` splitting (`DataUrlError.NotADataUrl` / `NoComma`), case-insensitive
  trailing `;base64` detection with optional whitespace, implicit `text/plain` prefix when
  header starts with `;`, URL normalization of header bytes (C0, `>= 0x7F`, query `?`), and
  fallback to `text/plain;charset=US-ASCII`.
- **MIME parsing & serialization (`mime.blood`):** RFC 7230 / WHATWG HTTP token validation,
  quoted parameter values with `\` escaping and embedded semicolons, first-occurrence-wins
  deduplication (ASCII case-insensitive per WHATWG MIME Sniffing step 11.4, whereas
  `data-url 0.3.2` checked duplicates before lowercasing a subsequent parameter name),
  quoted-string token validation across `\t`, `U+0020..=U+007E`, and `U+0080..=U+00FF`, and
  canonical WHATWG serialization.
- **`forgiving-base64` (`base64.blood`):** all 4 `InvalidBase64Kind` variants
  (`UnexpectedSymbol`, `AlphabetSymbolAfterPadding`, `LoneAlphabetSymbol`, `Padding`),
  ASCII whitespace stripping (`0x09/0x0A/0x0C/0x0D/0x20`), optional padding (`0`/`1`/`2`),
  forgiving non-zero trailing bits, AVX2/WASM-SIMD128 fast decoding, streaming `Base64Decoder`,
  and fused 1-pass percent-decode + `#fragment` + forgiving-base64 decoding.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
MIT License (see `LICENSE`).
