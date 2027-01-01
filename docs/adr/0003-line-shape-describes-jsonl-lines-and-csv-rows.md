---
status: accepted
---

# `line-shape` describes `jsonl` lines and `csv` rows

Originally the OpenURCL paragraphs of urcl ADR 0011 and urcl ADR 0012, and the rejected
`row-shape` option of the latter, imported from urcl commit 141e577. What `jsonl` and `csv`
are, and what they do on failure, is URCL's and is defined in
[`RESERVED-FLAGS.md`][reserved-flags], sections 3.1 and 3.4; it is not restated here. See
[urcl ADR 0011][urcl-adr-0011] and [urcl ADR 0012][urcl-adr-0012] for why URCL reserves
them.

A Status node describes `jsonl` with a field apart from `shape`, `line-shape`, which each
line matches, because a Caller reads `jsonl` a line at a time (urcl-dxf). OpenAPI 3.2 makes
the same split for formats such as `application/jsonl`: its `schema` covers the whole
content and its `itemSchema` each item.

`csv` gets no field of its own. The same output is both a whole table and a series of rows,
so `shape` describes the first and `line-shape` the second, and a Schema gives either or
both (urcl-7pr). Under `csv` every cell is text, and a Shape gives back the types that the
cells lose. `shape` describes the output in
every Format but `jsonl`, and there it is not matched against the array of the lines.

## Considered options

- **One `shape` for `jsonl` too, matched against the array of its lines.** Rejected because
  a Caller of an Action that never ends has no whole array to check, and because one line
  can stand for a value or for an array of one.
- **`shape` read as one line under `jsonl`.** Rejected because one field would mean two
  things on an Action that offers both `json` and `jsonl`.
- **A `row-shape` field for `csv`.** Rejected because it would say what `line-shape` does.

## Consequences

- A Schema for an Action that offers both `json` and `jsonl` describes the data twice, once
  in `shape` and once in `line-shape`. A `$ref` keeps that short, but nothing checks that
  the two agree.
- A `line-shape` cannot say how many lines there are or in which order they come.
- A Schema that lists `csv` beside a `line-shape` has that `line-shape` describe the rows
  too.
- Every OpenURCL Schema that conformed still does, and `openurcl` stays `"0.1"`.

[reserved-flags]: https://github.com/mice-labs/urcl/blob/141e577a88e1cddb97d072b9d8c6d8819f11532bb6b72097bf87ef2d9a158846/RESERVED-FLAGS.md
[urcl-adr-0011]: https://github.com/mice-labs/urcl/blob/141e577a88e1cddb97d072b9d8c6d8819f11532bb6b72097bf87ef2d9a158846/docs/adr/0011-jsonl-is-the-stream-format-under-the-same-rules.md
[urcl-adr-0012]: https://github.com/mice-labs/urcl/blob/141e577a88e1cddb97d072b9d8c6d8819f11532bb6b72097bf87ef2d9a158846/docs/adr/0012-csv-is-reserved-with-untyped-cells-and-a-header.md
