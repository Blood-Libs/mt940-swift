# NOTICE

`mt940_swift` (`Blood-Libs/mt940-swift`) is an independent, clean-room pure Blood
implementation of a SWIFT MT940 (Customer Statement Message) & SEPA/ZKA `:86:`
parser, zero-allocation SIMD streaming engine, exact fixed-point balance
reconciler, bank-quirk sanitizer suite, and canonical MT940 encoder.

## Upstream Reference Studied

- **Crate:** `mt940` `1.1.1` on crates.io (`svenstaro/mt940-rs`)
  - **Repository:** `https://github.com/svenstaro/mt940-rs`
  - **Crates.io tarball:** `https://static.crates.io/crates/mt940/mt940-1.1.1.crate`
  - **Tarball SHA-256:** `f96338648d5d82d66f5738f75b010dbc29b1ea47843b25974eb0b91f4f5eb4cc`
  - **VCS Git SHA-1 (`.cargo_vcs_info.json`):** `2f96ba4685a74213f3c5267ee4c0ad34572f3983`
  - **Original Author / Copyright:** Copyright 2018 Sven-Hendrik Haase (`svenstaro@gmail.com`)
  - **Original License:** MIT License (`LICENSE` in `mt940-1.1.1.crate`)

## Specifications & Standards Referenced

- **SWIFT FIN Category 9 — MT940 Customer Statement Message (ISO 15022):**
  mandatory/optional tag grammar (`:20:`, `:21:`, `:25:`, `:28:`/`:28C:`,
  `:60F:`/`:60M:`, `:61:`, `:86:`, `:62F:`/`:62M:`, `:64:`, `:65:`),
  SWIFT X-character set, `YYMMDD`/`MMDD` dates, comma-decimal amounts,
  `C`/`D`/`RC`/`RD` credit/debit & reversal indicators, and 57 SEPA/SWIFT
  transaction type identification codes.
- **German ZKA / FinTS / HBCI & SEPA `:86:` Structured Field Specification:**
  3-digit GVC business transaction code followed by `?00`..`?79` subfields and
  embedded SEPA remittance tags (`EREF+`, `MREF+`, `CRED+`, `SVWZ+`, `KREF+`,
  `ABWA+`, `ABWE+`).

This repository contains no code copied verbatim from any upstream Rust package;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see `LICENSE`).
