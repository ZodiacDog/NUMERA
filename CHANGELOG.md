# Changelog

## Unreleased (audit fixes, 2026-11)

- Licensed the project under Apache-2.0 with a NOTICE naming ML
  Innovations Research Lab (Michael L. McKnight). The earlier “Free. No
  license” wording was legally all-rights-reserved.
- Restored `.gitignore` and `.github/ISSUE_TEMPLATE/math_error.md` from
  the bundled tarball (they had been dropped on the GitHub upload).
- Set `Cargo.toml` version to **0.1.0** to match `numera::VERSION`, the
  demo, the unit tests, and the SCRAWL sources (it had said 1.0.0).
- Corrected the README domain table to the library counts: Pre-Algebra
  18, Algebra 13, Advanced Algebra 15, Trigonometry 8, Calculus 14,
  Linear Algebra 12, Abstract & Applied 14 (total still 111).
- Clone URL is https://github.com/ZodiacDog/NUMERA. Email typo
  (`ml.innovations...`) corrected. Removed duplicate `NUMERA_README.md`
  and `NUMERA_PROJECT_SUMMARY.md`.
- Rust tests remain 330 unit + 2 doctests. SCRAWL’s 38 self-tests are
  documented in source but are not run here (no VM in this repo).

Contributor: Korg (AI assistant, Grok Bot).
