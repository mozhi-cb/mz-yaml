# Changelog

## 1.0.0 - 2026-12-10

### Added
- `parse(text)`: pure-Mozhi parser for the documented YAML subset
  (2-space block maps, `- ` sequences of scalars/maps, quoted and unquoted
  scalars, ints/floats/bools/null, empty `[]`/`{}`), with line-numbered
  errors for tabs, flow style, anchors, block scalars, multi-document
  streams, nested sequences and inline comments.
- `dump(value)`: emits maps/arrays as the same YAML subset with automatic
  quoting so documents round-trip.
- Test suite with round-trip and invalid-input coverage; examples/demo.mz.
