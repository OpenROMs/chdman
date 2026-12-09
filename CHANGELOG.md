# Changelog

## v1.0.1 — 2026-12-09

- Define `LSB_FIRST` for little-endian targets, matching MAME's build system.
  This fixes the `Data SHA1` and `Overall SHA1` fields in CHD headers, which
  were written in big-endian byte order by v1.0.0 while the compressed payload
  remained correct.
- Add a release CI check that `createraw`'s `Data SHA1` equals `sha1sum` of the
  input, preventing regressions.

CHD files created by v1.0.1 are byte-identical to `chdman-simd` v1.0.0 and
upstream MAME 0.289 output, including the SHA-1 header fields. Files created
by v1.0.0 still extract correctly; only their stored SHA-1 values are wrong.

## v1.0.0 — 2026-12-02

- Initial standalone extraction of MAME 0.289 `chdman`.
