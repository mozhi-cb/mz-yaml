# mz_yaml

A pure-Mozhi YAML **subset** parser and emitter. `parse(text)` turns YAML text
into Mozhi values (maps, arrays, strings, ints, floats, booleans, null);
`dump(value)` turns those values back into YAML text. Everything is implemented
in Mozhi itself with no dependencies.

**Supported subset** (this is not a full YAML implementation, and it says so):

- Block mappings with 2-space indentation and block sequences (`- `) whose
  items are scalars or mappings. For a mapping item the first key follows the
  dash inline (`- name: Ada`) and continuation keys sit at dash-indent + 2.
- Scalars: double-quoted strings (escapes `\n \t \r \" \\ \0`), single-quoted
  strings (`''` escape), unquoted ints, floats (`1.5` style), `true`/`false`
  (case-insensitive), `null`/`~`, and plain strings. The empty collections
  `[]` and `{}` are accepted so empty containers round-trip.
- Full-line comments and blank lines are skipped; LF and CRLF endings work.
- Unsupported syntax is rejected with a clear error naming the line: tabs,
  non-empty flow collections (`[1, 2]`, `{a: 1}`), anchors/aliases (`&`, `*`),
  block scalars (`|`, `>`), tags/directives (`!`, `%`), multi-document streams
  (`---`), nested sequences, inline (trailing) comments, and duplicate
  documents. Duplicate mapping keys are allowed; the last value wins.

## Install

```
mz i github:mozhi-cb/mz-yaml@v1.0.0
```

## Quick start

```
import mz_yaml
let y = mz_yaml

let r = y.parse("service:\n  name: mozhi\n  tags:\n    - web\n    - api")
if r.ok {
    echo(r.value.service.name)          # mozhi
    let d = y.dump(r.value)
    echo(d.value)                       # the same document, re-emitted
}
```

## API

### parse(text)

Parses a YAML-subset document into a Mozhi value.

- `text` (string): the YAML document.
- Returns `{ok: true, value: <map|array|scalar>}` on success.
- On invalid input returns `{ok: false, error: "parse: line N: <reason>"}`;
  reasons name the offending construct (tabs, flow collections, anchors,
  block scalars, multi-document streams, nested sequences, inline comments,
  over-indentation, unterminated quotes, empty document).
- Example: `mz_yaml.parse("a: 1")` → `{ok: true, value: {a: 1}}`.

### dump(value)

Emits a Mozhi value as YAML-subset text.

- `value` (map or array): the value to emit. Nested maps and arrays are
  emitted as block structures; arrays inside sequences are rejected.
- Returns `{ok: true, value: "<yaml text>"}` (each line ends with `\n`;
  an empty top-level map/array dumps as `{}` / `[]`).
- On invalid input returns `{ok: false, error: "dump: <reason>"}` — for
  example non-container input, non-string keys, or nested arrays inside
  sequences. Strings that would re-parse as another type (`"true"`, `"123"`,
  `"a: b"`, empty, leading/trailing spaces) are double-quoted with escapes
  so `parse(dump(v))` round-trips.
- Example: `mz_yaml.dump({a: 1})` → `{ok: true, value: "a: 1\n"}`.

## Testing

```
mz test
```

The suite covers scalar types, nesting, sequences of maps, quoting round
trips, empty containers, comments/CRLF, and the documented error paths.

## License

MIT — Copyright (c) 2026 mozhi-cb. See LICENSE.
