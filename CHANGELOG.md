# Changelog

All notable changes to the **sasso** Python package are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The package version floats independently of the `sasso` compiler crate; each
release notes the exact core crate version it bundles.

## [Unreleased]

## [0.2.0] - 2026-12-15

### Changed

- Bundle [sasso 0.23.2](https://github.com/momiji-rs/sasso/blob/v0.23.2/CHANGELOG.md)
  in place of 0.6.3. The Python API is unchanged. The compiler now checks
  more argument errors, including duplicate positional and named arguments,
  and rejects invalid extensions across media queries. Review any affected
  stylesheets when upgrading.
- Refresh the vendored C binding. `compiler_version()` now reads the version
  directly from the linked compiler. The C struct layouts are unchanged.

## [0.1.2] - 2026-06-25

Bundles the `sasso` compiler crate **v0.6.3** (was v0.6.0), which brings
byte-for-byte dart-sass parity for the trailing newline.

### Fixed (via `sasso` core >= 0.6.3)

- `compile(...)` no longer appends a trailing newline. The C ABI is dart-sass's
  **library** API, which — unlike the `sass` CLI — does not terminate its output
  with `\n`, for both expanded and compressed styles. Output is now byte-for-byte
  identical to dart-sass's `compileString().css`. If you previously relied on the
  trailing newline (e.g. writing the result straight to a `.css` file), append it
  yourself: `Path("out.css").write_text(sasso.compile(src) + "\n")`.

## [0.1.1] - 2026-06-15

Bundles the `sasso` compiler crate **v0.6.0** (unchanged from 0.1.0).

### Added

- musllinux (Alpine) wheels for x86_64 and aarch64, built with
  `-C target-feature=-crt-static` (the musl target's default static C runtime
  can't produce a cdylib). Adds Alpine to the prebuilt-wheel coverage.

## [0.1.0] - 2026-06-15

Initial release. In-process SCSS/Sass → CSS via a `ctypes` binding over the
`libsasso` C ABI, bundling the `sasso` compiler crate **v0.6.0**.

### Added

- `sasso.compile(source, *, style="expanded", syntax="scss", load_paths=None,
  url=None, importer=None) -> str` — compile a stylesheet string to CSS.
- `sasso.SassoError` carrying `.message`, `.line`, and `.column`.
- `sasso.Importer` (ABC) for custom `@use`/`@forward`/`@import` resolution, with
  dart-sass-style two-phase `canonicalize(...)` + `load(...) -> LoadResult`.
  Exceptions raised inside an importer surface as `SassoError` with the original
  chained as `__cause__`.
- `sasso.LoadResult(contents, syntax="scss", source_map_url=None)`.
- `sasso.compiler_version()` (the bundled compiler version) and a PEP 561
  `py.typed` marker (the package is fully type-hinted).
- Prebuilt platform wheels for Linux (manylinux/glibc, x86_64 + aarch64),
  macOS (arm64 + x86_64), and Windows (x86_64). A single native library per
  `(OS, arch)` serves every CPython 3.x — this is a ctypes binding, not a
  CPython C-extension — plus a buildable-from-source sdist. (musllinux/Alpine
  wheels followed in the next release.)
