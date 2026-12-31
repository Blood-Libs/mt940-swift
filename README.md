# `mt940_swift` — Pure Blood Zero-Alloc SWIFT MT940 & SEPA/ZKA Parser

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/mt940-swift@v0.1.0 --name mt940_swift` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification references are documented in
  [`NOTICE.md`](NOTICE.md).
