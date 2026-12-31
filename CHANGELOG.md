# Changelog

All notable changes to `mt940_swift` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Exact financial primitives (`types.blood`):**
  - Gregorian-validated `Date` (including leap years and Feb 29/30 checks) and
    `EntryDate` (`resolve_year` and year-boundary `resolve_nearest_year`).
  - `CreditDebit` (`Credit`, `Debit`, `ReverseCredit`, `ReverseDebit` with exact
    signed cash-flow direction), `BalanceKind` (`Final`, `Intermediate`),
    inline 3-byte `Currency` (ISO 4217), and exact base-10 fixed-point `Amount`
    (`mantissa: u64`, `scale: u8`, `from_parts`, `whole`, `frac`, `normalized`,
    `value_eq`, loss-free `to_minor_units`, `to_cents`, `signed_minor_units`).
  - `Balance`, `AvailableBalance`, `StatementNo`, `TxTypePrefix` (`N`/`F`/`S`),
    inline `@derive(Copy)` `TxTypeCode` covering all 57 SWIFT/SEPA codes plus
    zero-alloc `NonStandard`, `StructuredInfo86`, `SepaTags`, `Info86`,
    `Transaction`, `Statement`, and exact integer `Statement.reconcile_balances()`.
- **Zero-allocation SIMD streaming engine (`stream.blood`):**
  - `Mt940TagIter`, `Mt940Stream`, `Subfield86Iter`, `SepaTagIter`,
    `scan_mt940_summary`, and `fold_mt940_stream` backed by SIMD
    `std.bytes.find_byte` and `std.bytes.is_valid_utf8`, all proven at
    `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Owned DOM parser & bank-quirk sanitizers (`parser.blood`):**
  - `parse_mt940`, `parse_mt940_str`, `parse_mt940_with_options` (`strict` &
    `lenient` modes), `parse_mt940_lenient`, `parse_fields`, `parse_sepa_tags`,
    `StructuredInfo86.sepa_tags`, and upstream-compatible sanitizers
    (`sanitize`, `to_swift_charset`, `strip_stuff_between_messages`,
    `strip_excess_tag86_lines`).
- **Canonical SWIFT MT940 writers (`writer.blood`):**
  - `Mt940Writer` (`std.bytes.Bytes`) and `@derive(Copy)` zero-allocation
    `SliceMt940Writer` (`mut [u8]` with atomic rollback on `.BufferTooSmall`),
    supporting CRLF/LF, optional `-` block separators, and 65-column `:86:` wrap.
- **Verification suite:** 50 tests across `parser_tests.blood`,
  `writer_tests.blood`, and `stream_property_tests.blood` covering upstream
  `mt940 1.1.1` bank fixtures and error cases, `@budget(max_heap_allocs: 0)`
  proofs, `std.Tape` round-trip/reconciliation/differential property tests, and
  zero-trap fuzzing (`caps: []`, `0 unsafe`, `0` external deps, `0 lint findings`).
