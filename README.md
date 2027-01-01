# `mt940_swift` — Pure Blood Zero-Alloc SWIFT MT940 & SEPA/ZKA Parser

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mt940-swift/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mt940-swift/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mt940-swift@v0.1.0 --name mt940_swift`
> **Docs & Benchmarks:** [blood-libs.github.io/mt940-swift/](https://blood-libs.github.io/mt940-swift/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.506 ms | 11.627 ms | **Blood 23.00× faster** |
| WASM32 `Oz` gz | 12.5 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 174.8 KiB / 1888 KiB | 503.0 KiB / 3920 KiB | -65% ELF |
| LLVM Tests | 50/50 passed (1.51s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **SWIFT MT940 (Customer Statement Message)**
and **SEPA/ZKA `:86:`** bank statement parser, SIMD streaming engine, exact
fixed-point balance reconciler, sanitizer suite, and canonical encoder in pure
**Blood `v0.0.26`**, with full parity against Rust
[`mt940 1.1.1`](https://crates.io/crates/mt940/1.1.1).

## Capabilities & Scope

- **Exact Financial Primitives (`types.blood`):**
  - `Date` (Gregorian calendar & leap-year validation, rejecting e.g. Feb 30),
    `EntryDate` (`resolve_year` + Dec/Jan rollover `resolve_nearest_year`).
  - `CreditDebit` (`Credit`, `Debit`, `ReverseCredit` `"RC"` = `-`, `ReverseDebit`
    `"RD"` = `+`), `BalanceKind` (`Final` `:60F/:62F`, `Intermediate` `:60M/:62M`),
    inline 3-byte ISO-4217 `Currency`, and exact base-10 fixed-point `Amount`
    (`mantissa: u64`, `scale: u8`, loss-free `to_minor_units`, `to_cents`,
    `signed_minor_units`, `value_eq`, `normalized`).
  - All 57 standard SWIFT/SEPA `TxTypeCode` values plus zero-alloc inline
    `NonStandard` (`@derive(Copy)`), `StatementNo`, `Balance`, `AvailableBalance`,
    `StructuredInfo86` (`?00`..`?79`), `SepaTags` (`EREF+`, `MREF+`, `CRED+`,
    `SVWZ+`, `KREF+`, `ABWA+`, `ABWE+`), `Transaction`, `Statement`, and exact
    checked-integer `Statement.reconcile_balances()`.
- **Zero-Allocation SIMD Streaming (`stream.blood`, `@budget(max_heap_allocs: 0)`):**
  - `Mt940TagIter` (`@derive(Copy)`) scans multi-statement files line-by-line via
    SIMD `std.bytes.find_byte`, handling preamble headers and multi-line `:86:` /
    `:61:` continuations without heap allocation.
  - `Mt940Stream` (`@derive(Copy)`) enforces full SWIFT MT940 tag-ordering rules
    and emits typed `Mt940Event`s across concatenated statements with 0 heap allocs.
  - `Subfield86Iter` & `SepaTagIter` (`@derive(Copy)`) decode ZKA `?00`..`?79`
    subfields and SEPA `EREF+`/`MREF+`/`CRED+`/`SVWZ+` tags with 0 heap allocs.
  - `scan_mt940_summary` and `fold_mt940_stream` process entire multi-statement
    MT940 corpora in a single zero-allocation pass.
- **Owned DOM Parser & Bank-Quirk Sanitizers (`parser.blood`):**
  - `parse_mt940`, `parse_mt940_str`, `parse_mt940_with_options` (strict
    `mt940 1.1.1` mode vs lenient mode accepting `-` block separators, ZKA `?63`,
    `'S'` SWIFT tx type prefix, and >6-line `:86:` blocks), and `parse_fields`.
  - Upstream-compatible sanitizers: `to_swift_charset`,
    `strip_stuff_between_messages`, `strip_excess_tag86_lines`, and `sanitize`.
- **Canonical SWIFT MT940 Writers (`writer.blood`):**
  - `Mt940Writer` (`std.bytes.Bytes`) supporting CRLF/LF, comma decimal amounts,
    optional `-` block terminators, and automatic 65-column `:86:` wrapping.
  - `SliceMt940Writer` (`@derive(Copy)`) writing directly into caller `mut [u8]`
    buffers with atomic rollback on `.BufferTooSmall` and 0 heap allocations.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `Mt940TagIter`, `Mt940Stream`,
  `Subfield86Iter`, `SepaTagIter`, `scan_mt940_summary`, `fold_mt940_stream`,
  and `SliceMt940Writer` all pass `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Property-tested & fuzz-hardened:** 50 tests across `parser_tests.blood`,
  `writer_tests.blood`, and `stream_property_tests.blood` covering real bank
  fixtures from `svenstaro/mt940-rs 1.1.1` (Danske Bank, CMXL, Betterplace SEPA,
  Sparkasse, Rabobank, ABN AMRO, ING), all special-case errors, `std.Tape`
  round-trip/reconciliation/differential proofs, and arbitrary-byte zero-trap fuzzing.

## Installation

Add `mt940_swift` to your `package.blood`:

```blood
Package {
    name: "my_treasury"
    src: "."
    deps: [
        Dep { name: "mt940_swift", git: "https://github.com/Blood-Libs/mt940-swift", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse, Inspect SEPA `:86:` Tags, and Reconcile Balances

```blood
let raw: str = ":20:STMT-001\r\n:25:DE89370400440532013000\r\n:28C:00001/001\r\n:60F:C260101EUR1000,00\r\n:61:2601020102CR250,50NTRFINV100//BK100\r\n:86:166?00SEPA GUTSCHRIFT?100399?20EREF+E2E-100 SVWZ+Invoice 100?30COBADEFFXXX?31DE44500105175407324931?32Example Corp\r\n:62F:C260102EUR1250,50\r\n"

let stmts: Vec<mt940_swift.Statement> = mt940_swift.parse_mt940_str(raw)?
let s: mt940_swift.Statement = stmts[0u64]

let report: mt940_swift.ReconciliationReport = s.reconcile_balances()?
assert report.balanced
assert report.actual_closing_minor == 125050i64

if s.transactions[0u64].info_86 is .Some(.Structured { fields }) {
    let sepa: mt940_swift.SepaTags = fields.sepa_tags()
    assert sepa.eref == .Some("E2E-100")
    assert sepa.svwz == .Some("Invoice 100")
}
```

### Zero-Allocation Streaming (`@budget(max_heap_allocs: 0)`)

```blood
let sum: mt940_swift.Mt940Summary = mt940_swift.scan_mt940_summary(mt940_bytes)?
assert sum.reconciled_statements == sum.statements

let st: mt940_swift.Mt940Stream = mt940_swift.Mt940Stream.new(mt940_bytes)
loop {
    let .Some(ev) = st.next(mt940_bytes)? else { break }
    match ev {
        .Transaction { tx } => {
            let _ = tx.amount.to_cents()?
        }
        _ => (),
    }
}
```

### Canonical Round-Trip Serialization

```blood
let encoded: str = mt940_swift.format_statements(stmts)?
let reparsed: Vec<mt940_swift.Statement> = mt940_swift.parse_mt940_str(encoded)?
assert reparsed == stmts
```

## Parity & Coverage vs Upstream `mt940 1.1.1`

| Capability | Rust `mt940 1.1.1` | `mt940_swift` `v0.1.0` |
|---|---|---|
| Mandatory & optional tags (`:20:`, `:21:`, `:25:`, `:28:`/`:28C:`, `:60F/M:`, `:61:`, `:86:`, `:62F/M:`, `:64:`, `:65:`) | Yes | Yes |
| Multiple concatenated statements in a single buffer | Yes | Yes |
| Multiple `:65:` forward available balances | Keeps last only | Preserves all (`Vec`) + `.forward_available_balance()` last accessor |
| `:61:` `C`/`D`/`RC`/`RD`, optional `entry_date`, `funds_code`, `//bank_ref`, `supplementary` | Yes (note: maps `"RC"`->`ReverseDebit`, `"RD"`->`ReverseCredit`) | Yes (official ISO 15022 names + exact `.sign()`) |
| All 57 SWIFT/SEPA transaction type codes + `NonStandard` | Yes (`String` alloc for non-standard) | Yes (inline `@derive(Copy)` 3-byte `NonStandard`, 0 allocs) |
| Exact fixed-point decimal amounts (no float rounding) | Yes (`rust_decimal`) | Yes (pure `Amount { mantissa, scale }` + exact minor units) |
| Structured ZKA `:86:` subfields (`?00`..`?79`) | `?00`..`?62`, `?70`..`?79` (`?63` rejected) | Strict parity + optional `?63` in lenient mode |
| SEPA remittance tag extraction (`EREF+`/`MREF+`/`CRED+`/`SVWZ+`/`KREF+`/`ABWA+`/`ABWE+`) | No | Yes (`SepaTagIter` 0-alloc + `StructuredInfo86.sepa_tags`) |
| Exact balance reconciliation (`opening + sum(txs) == closing`) | No | Yes (`Statement.reconcile_balances()`) |
| Zero-allocation streaming API (`@budget(max_heap_allocs: 0)`) | No (`pest` + `Vec`/`String`) | Yes (`Mt940TagIter`, `Mt940Stream`, `scan_mt940_summary`, `fold_mt940_stream`) |
| Bank-quirk sanitizers (`to_swift_charset`, `strip_stuff_between_messages`, `strip_excess_tag86_lines`) | Yes (`deunicode` + `pest`) | Yes (pure Blood, 0 external deps) |
| Canonical SWIFT MT940 writer / round-trip encoder | No | Yes (`Mt940Writer` + zero-alloc `SliceMt940Writer`) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | No (`chrono` default pulls `wasm-bindgen`) | Yes (`caps: []`, `0 unsafe`, `0` host imports) |

## Known Limitations

- `mt940_swift` is **sans-I/O** (`caps: []`, `0 unsafe`): reading `.sta`/`.mt940`
  files or writing to sockets/disk is delegated to the caller's host layer.
- Two-digit SWIFT years (`YYMMDD`) follow `mt940 1.1.1` by mapping `00..=99` to
  `2000..=2099`.
- `to_swift_charset` covers Latin-1 Supplement and common Central/Eastern European
  diacritics (`äöüÄÖÜß`, French/Spanish/Portuguese/Nordic/Polish) with zero external
  tables, replacing any remaining non-SWIFT Unicode characters with `.`.
- MT942 intraday statement extensions (`:34F:` floor limit, `:13D:` timestamp,
  `:90D:`/`:90C:` summary counts) are out of scope for `v0.1.0` and planned for a
  future release.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mt940` 1.1.1 + `chrono` 0.4 + `rust_decimal` 1.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`15191871990453537493`), ABBA interleaving, and `5×` liveness gates. Full harness and all 270 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 263-mt940-swift Benchmark Workload (SWIFT MT940 Multi-Statement Corporate Bank Statement Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.506 ms/call | 11.627 ms/call | **Blood 23.00× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1888 KiB | 3920 KiB | -52% |
| **Native ELF binary** (stripped release) | 174.8 KiB | 503.0 KiB | -65% |
| **Release build time** (cold) | 2.9s | 14.4s | 5.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.717 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 39.1 KiB / **14.0 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 27.3 KiB / **12.5 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=50 executed=50 passed=50 failed=0 skipped=0 refused=0` (1.51s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 23.00× faster natively** (`0.506 ms` vs `11.627 ms`) and Blood runs **100% freestanding in WASM32** (`0.717 ms`, `12.5 KiB` `Oz` gz, `0` host imports), whereas `mt940` 1.1.1 + `chrono` 0.4 + `rust_decimal` 1.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -65% native ELF, and -52% Peak RSS.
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
- Upstream attribution and specification references are documented in
  [`NOTICE.md`](NOTICE.md).
