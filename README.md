# `data_url` — Pure Blood Zero-Alloc WHATWG `data:` URL & `forgiving-base64` Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/data-url/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/data-url/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/data-url@v0.1.0 --name data_url`
> **Docs & Benchmarks:** [blood-libs.github.io/data-url/](https://blood-libs.github.io/data-url/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.191 ms | 0.411 ms | **Blood 2.15× faster** |
| WASM32 `Oz` gz | 10.0 KiB | 16.3 KiB | -38% |
| Native ELF / RSS | 170.8 KiB / 1892 KiB | 316.3 KiB / 2424 KiB | -46% ELF |
| LLVM Tests | 81/81 passed (1.05s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **WHATWG Fetch Standard `data:` URL processor, MIME Sniffing
parser/serializer, and SIMD `forgiving-base64` decoder/encoder** in pure **Blood `v0.0.26`**
with full semantic parity against [`servo/rust-url`](https://github.com/servo/rust-url)'s
`data-url` (`0.3.2`, 94.9M+ downloads, `MIT OR Apache-2.0`).

## Capabilities & Scope

- **Zero-Allocation `data:` URL Processor (`data_url.blood`):**
  - `process_bytes(input)` / `process_bytes_range(input, start, end)` -> `DataUrlView`
    (56-byte `@derive(Copy)` cache-line view, proven `@budget(max_heap_allocs: 0)`).
  - Exact WHATWG `data:` URL rules: leading/trailing C0 control & space trimming (`<= 0x20`),
    ASCII `\t\n\r` stripping inside `data:` scheme, `;base64`, and body, first-comma-before-`#`
    splitting (`DataUrlError.NotADataUrl` / `NoComma`), case-insensitive `;base64` suffix
    detection with optional whitespace, implicit `text/plain` when starting with `;`, header
    URL percent-encoding of C0/non-ASCII/query bytes, and fallback to
    `text/plain;charset=US-ASCII`.
  - Fused 1-pass `decode_body_into(view, input, mut out) -> DecodeReport` combining
    percent-decoding (`%HH`), `\t\n\r` stripping, `#fragment` splitting, and SIMD
    `forgiving-base64` decoding with zero heap allocations.
  - Zero-copy fast MIME slices (`fast_type_slice`, `fast_subtype_slice`, `is_fast_text_plain`)
    plus zero-alloc `write_type`, `write_subtype`, `get_parameter_into`,
    `write_mime_serialized`, and `encode_fragment_into`.
- **SIMD `forgiving-base64` Engine (`base64.blood`):**
  - AVX2 / WASM-SIMD128 32-byte and 16-byte Muła-Lemire validation & unpacking fast paths
    paired with a 256-byte single-load LUT and 4-byte scalar quad path; automatically
    re-enters SIMD after line wraps (`\r\n` / `\n`) and whitespace.
  - `forgiving_base64_decode_into` / `forgiving_base64_decode_range_into`
    (`@budget(max_heap_allocs: 0)`), `forgiving_base64_decode`, `forgiving_base64_decode_str`,
    and `@derive(Copy)` streaming `Base64Decoder` (`feed_into`, `feed_bytes`, `feed_cb`,
    `finish_into`, `finish_bytes`, `finish_cb`).
  - Full parity for all 4 `InvalidBase64Kind` variants (`UnexpectedSymbol`,
    `AlphabetSymbolAfterPadding`, `LoneAlphabetSymbol`, `Padding`).
- **WHATWG MIME Sniffing Parser & Serializer (`mime.blood`):**
  - Zero-allocation `parse_mime_view` / `parse_mime_view_range` -> `MimeView` +
    `MimeParamCursor` (exact O(1) bloom-filtered first-wins deduplication across arbitrary
    parameter counts, zero heap allocations).
  - Owned `Mime` (`Mime.parse`, `Mime.new`, `Mime.default_data_url`, `matches`,
    `get_parameter`, `get_parameter_cloned`, `param_count`, `format_into`, `to_string`).
- **Ergonomic Owned API & Encoders (`data_url.blood`, `encode.blood`):**
  - `DataUrl.process(s)`, `mime_type()`, `is_base64()`, `decode_to_vec()`,
    `decode_with_fragment()`, streaming `decode(cb)`, and `FragmentIdentifier.to_percent_encoded()`.
  - Zero-alloc (`encode_data_url_base64_into`, `encode_data_url_percent_into`) and owned
    (`encode_data_url_base64`, `encode_data_url_base64_with_fragment`,
    `encode_data_url_percent`, `encode_data_url_percent_with_fragment`) encoders.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** `process_bytes`,
  `decode_body_into`, `forgiving_base64_decode_into`, `Base64Decoder.feed_into/finish_into`,
  `parse_mime_view`, `MimeParamCursor`, `encode_fragment_into`, and `encode_data_url_*_into`
  all pass `@budget(max_heap_allocs: 0)` proofs in the Blood BIR VM.
- **Exhaustively verified:** 81 test suites in `data_url_tests.blood` and
  `budget_property_tests.blood` covering 100% of WPT `data-urls.json` (78 cases),
  `base64.json` (80 cases), `mime-types.json` (93 cases), all 256 Latin-1 code points of
  `generated-mime-types.json` (881 cases), 6 `@budget(max_heap_allocs: 0)` proofs,
  5 `std.Tape` property suites, and 3 zero-trap fuzz suites.

## Installation

Add `data_url` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "data_url", git: "https://github.com/Blood-Libs/data-url", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Owned API (`DataUrl.process`)

```blood
let url: data_url.DataUrl = data_url.DataUrl.process("data:,Hello%20World!")?
let (body, frag) = url.decode_with_fragment()?

assert url.mime_type().matches("text", "plain")
assert url.mime_type().get_parameter("charset") == .Some("US-ASCII")
assert std.bytes.eq(body.view_of(), "Hello World!")
assert frag.is_none()
```

### Zero-Alloc API (`process_bytes` + `decode_body_into`)

```blood
let raw: str = "data:application/json;charset=utf-8;base64,eyJvayI6dHJ1ZX0=#payload"
let view: data_url.DataUrlView = data_url.process_bytes(raw)?
assert view.is_base64()
assert view.param_count() == 1u64

let out: [u8; 64] = [0u8; 64]
let rep: data_url.DecodeReport = data_url.decode_body_into(view, raw, mut out)?
assert std.bytes.eq(out[0u64..rep.written], "{\"ok\":true}")
assert rep.fragment is .Some(fs) && std.bytes.eq(fs.slice(raw), "payload")
```

### Encoding Roundtrip

```blood
let encoded: str = data_url.encode_data_url_base64("image/svg+xml", "<svg/>")
assert encoded == "data:image/svg+xml;base64,PHN2Zy8+"
```

## Parity & Coverage vs Upstream `data-url 0.3.2`

| Capability | Upstream `data-url 0.3.2` | `data_url` `v0.1.0` |
|---|---|---|
| `DataUrl::process` / `DataUrlError` (`NotADataUrl`, `NoComma`) | Yes | Yes (`DataUrl.process` + zero-alloc `process_bytes`) |
| WPT `data-urls.json` (78 cases, incl. `pretend_parse_data_url`) | Yes | Yes (78/78 verified) |
| WPT `base64.json` (80 cases) & all 4 `InvalidBase64Details` | Yes | Yes (80/80 + SIMD AVX2/WASM128 fast path) |
| WPT `mime-types.json` (93) & `generated-mime-types.json` (881) | Yes | Yes (100% verified) |
| `Mime` (`type_`, `subtype`, `parameters`, `matches`, `get_parameter`, `Display`) | Yes | Yes (+ zero-alloc `MimeView` & `MimeParamCursor`) |
| `decode`, `decode_to_vec`, `FragmentIdentifier::to_percent_encoded` | Yes | Yes (+ zero-alloc `decode_body_into` & `encode_fragment_into`) |
| Streaming `forgiving_base64::Decoder` | Yes | Yes (`Base64Decoder`, zero-alloc + callback + `Bytes`) |
| `data:` URL builders (`encode_data_url_base64`, `encode_data_url_percent`) | No | Yes (owned + zero-alloc `*_into`) |

## Known Limitations

- In the zero-allocation `DataUrlView` path, headers requiring URL normalization (`\t\n\r`,
  C0 controls, bytes `>= 0x7F`, or `?`) use a 1024-byte stack scratch buffer and fall back to
  `text/plain;charset=US-ASCII` if the normalized header exceeds 1024 bytes. The owned
  `DataUrl.process` / `DataUrlView.to_mime` API supports arbitrarily long normalized headers.
- Duplicate MIME parameter detection compares parameter names ASCII case-insensitively per
  WHATWG MIME Sniffing Standard step 11.4 (first valid occurrence wins).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `data-url` 0.3.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`13346511584825002549`), ABBA interleaving, and `5×` liveness gates. Full harness and all 280 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 277-data-url Benchmark Workload (WHATWG `data:` URL Processing, MIME Parsing & `forgiving-base64` / Percent Decoding)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.191 ms/call | 0.411 ms/call | **Blood 2.15× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1892 KiB | 2424 KiB | -22% |
| **Native ELF binary** (stripped release) | 170.8 KiB | 316.3 KiB | -46% |
| **Release build time** (cold) | 2.4s | 2.4s | 1.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.244 ms/call | 0.574 ms/call | **Blood 2.36× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 29.8 KiB / **10.9 KiB** | 42.2 KiB / 17.4 KiB | -37% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 22.1 KiB / **10.0 KiB** | 34.7 KiB / 16.3 KiB | -38% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=81 executed=81 passed=81 failed=0 skipped=0 refused=0` (1.05s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.15× faster natively** (`0.191 ms` vs `0.411 ms`) and **Blood is 2.36× faster in WASM32** (-38% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -22% Peak RSS.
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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
