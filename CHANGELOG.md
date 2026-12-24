# Changelog

## 0.1.0 - 2026-12-24

### Added

- Initial public release of `bloodfetch` as a standalone universal Blood
  library.
- Structured configuration and result types: `FetchOptions`, `FetchResult`,
  `FetchError`, `FetchErrorKind`, `ContentKind` and `Link`.
- Pure content pipeline (`process_response`) with charset decoding, HTML/PDF
  extraction, JSON pretty-printing, XML and text handling, link collection,
  metadata recovery and `max_chars` truncation.
- Policy-aware `fetch_url` built on `bloodpreflight.preflight` and the
  injectable `bloodtransport.Transport` service with structured network,
  status, preflight and unsupported-content errors.
- ETag/Last-Modified-aware file cache (`cache_key`, `fetch_cached`) backed by
  `bloodcache`, including conditional `304` revalidation, stale returns and
  safe handling of missing or corrupt entries.
- Safe JSON serialization through `encode_result` and `decode_result`.
- Compiled example in `examples/fetch_example.blood` and deterministic offline
  tests in `fetch_tests.blood`.
- Standalone package manifest with toolchain `0.0.22`, published Git
  dependencies pinned to `v0.1.0` tags, source capability edges, minimal grants
  for the transitive `http` stack, generated `package.lock`, MIT license and
  GitHub Actions CI workflow.

### Notes

- Consumers of the published package must add the direct `caps` on
  `bloodfetch` and the grants for the transitive `bloodcache`,
  `bloodpreflight`, `bloodtransport` and `http` stack printed by `blood pkg
  lock`; see the README installation section.
