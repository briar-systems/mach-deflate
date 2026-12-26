# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.2.1] - 2026-12-26

### Added

- `deflate.flush` writes out everything fed so far and keeps the stream open, as zlib's `Z_SYNC_FLUSH` does (#36). `FLUSH_BOUND` is the most one flush adds to what `bound` says. The output of a stream that never flushes does not change.

## [0.2.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.1.4] - 2026-12-11

### Changed

- The compiler range is `^8`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.3] - 2026-12-11

### Changed

- The compiler range admits mach 8: `mach = ">=7.17.0, <9"`.
- The std dependency moves to 10.8.3, the first std release that admits mach 8.

## [0.1.2] - 2026-12-10

### Fixed

- `zlib.decompress` counted the inflater's read-ahead past a stream's end as consumed, so a caller reading zlib streams back to back, as a git packfile lays them out, lost the start of the next one. The call that finishes a stream gives those bytes back and reports exactly the stream's own length (#29).

## [0.1.1] - 2026-12-08

### Changed

- Requires mach `^7` instead of `^7.0.0-rc.1`, and CI and CD build with mach 7.0.0.

## [0.1.0] - 2026-11-23

### Added

- Initial release for Mach 7 and `std` `^10.0.0`: DEFLATE (RFC 1951) compression and decompression, zlib (RFC 1950) and gzip (RFC 1952) framing, shared Huffman tables, and Adler-32 and CRC-32 checksums.
