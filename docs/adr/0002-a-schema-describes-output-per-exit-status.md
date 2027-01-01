---
status: accepted
---

# A Schema describes output per exit status

Originally urcl ADR 0005, imported from urcl commit 141e577. Only the parts that define the
format of the Schema, OpenURCL, are kept here. The rules of URCL that it rests on are not
restated: where this text relies on one, it cites `RESERVED-FLAGS.md` or `SPEC.md` at that
commit, and the history of urcl ADR 0005's amendments stays there.

A Caller that reads a Schema should be able to tell what an Action prints, so that it can
parse the result and generate code for it. So an Action node gains one optional field,
`statuses`, a map of Status nodes, a sixth kind of node, which says what some or all of the
Action's exit statuses mean; each Status node can give a Shape of the data standard output
holds on that exit status. A Shape is a JSON Schema, draft 2020-12, embedded whole, and not
a node. Which values of `format` the Action offers, the Schema says by listing `format` in
the Action's `flags` as an ordinary `enum` Flag, whose `values` are the values offered; a
Flag node gains an optional `default` for every Flag that takes a value, `format` excepted.
A Status node can give a second Shape of each line or row, `line-shape`
([ADR 0003](0003-line-shape-describes-jsonl-lines-and-csv-rows.md)).

A Shape is given per exit status, not per Format, because `format` chooses only the
serialisation and a CLI SHOULD write the same data whichever Format is given
([`RESERVED-FLAGS.md`][reserved-flags], section 3.1: that already holds between `json`,
`yaml`, `toon` and `jsonl`, and is a SHOULD for `csv`, `text` and a CLI's own Formats), so
one Shape describes it in every Format but `jsonl`, which `line-shape` describes. Under
`json`, `yaml` and `toon` standard output holds one document whose value matches the
Shape; under a value of the CLI's own the Shape describes the data that Format holds, and
the `description` of the `format` Flag says how the Format carries it; under `text` the
Shape describes the data the text should hold, which has no form to check against it.
Meanings of statuses are stated per Action, as OpenAPI states a description per response,
not in one map at the root.

The key `default` in `statuses` describes every exit status the Action does not list, 0
included, as OpenAPI's `default` response covers every response not declared; an Action
with `statuses` SHOULD list 0, so that `default` describes its refusals and failures. The
refusals a CLI gives before it finds an Action get no node of their own. As OpenAPI
describes shared errors on every operation, they are described on the Actions, under their
exit status or under `default`, if at all, and a Schema that describes them SHOULD give the
same Shape on every Action that describes that exit status: a CLI that has found no Action
cannot choose one Action's Shape over another's. A Status node is a node so that a reference
can give one on many Actions, as OpenAPI shares a response by `$ref`, each Action able to
word its meaning in the reference's `description`. A SHOULD on a Schema is advice to its
author, not a conformance rule, so a Schema that does not follow either SHOULD still
conforms (urcl-ezr).

A Shape is JSON Schema whole because Callers, code generators and models already read it;
MCP's `outputSchema` is one. Its `$ref` is JSON Schema's own, starting from the document
that holds the Shape, so `#/definitions/...` reaches Shapes shared between Actions and
recursive ones. JSON Schema leaves the base of a schema embedded in a document of another
kind to that kind (2020-12 core, 9.1.1), and does not define a reference into a place it
does not know to hold a schema, so OpenURCL defines both: the base is the holding document,
and the value a fragment finds there is read as a JSON Schema. OpenAPI 3.1 relies on the
same reading for `#/components/schemas/...`, by deferring to RFC 3986, section 5.1 for the
base when no `$id` is given.

`format` is an ordinary Flag in the Schema because nothing else on the Action names the
Formats: with Shapes per exit status, listing it in `flags` states the Formats once. Section
6 of `OPENURCL.md` then checks it as any `enum` Flag, and the conformance rules that its
node is an `enum`, not `repeatable` and has no empty value make every refusal of `format` in
[`RESERVED-FLAGS.md`][reserved-flags], section 3.2 a command line the Schema does not
describe. Where `format` is refused there, standard output is empty (`SPEC.md`, section
4.2), so no Shape applies. Where `format` is not given, the CLI acts as if `--format=text`
were given, on
every Action (section 3.1 there), so the `format` node has no `default`, and its `required`
is `true` exactly where `text` is not among its `values`, which makes `format` not given
there a command line the Schema does not describe too (`OPENURCL.md`, sections 3.5 and 5).
Every Action offers at least one value of `format` (`RESERVED-FLAGS.md`, section 3.1), and a
Schema reads an Action node whose `flags` does not list `format` as if it listed one whose
`values` are `text` alone, a reading of the Schema's own: section 6 of `OPENURCL.md`
describes `--format=text` on it and no other `format`. The order of `values` carries no
meaning. A `default` is allowed only on a Flag with a `type`, is a value that `type`
matches, and is not given with `required: true`, where it would never apply. It takes no
part in which command lines a Schema describes.

## Considered options

- **Shapes per value of `format`, as OpenAPI keys response content by media type.** This was
  the first form of this decision: an `output` map keyed by the values of `format`, each
  entry holding Shapes by exit status. Dropped once `format` was settled to choose only the
  serialisation: a CLI then SHOULD write the same data in every Format, so the Shapes said
  the same thing once per value of `format`, with no conformance rule able to check that
  they agreed, since whether two JSON Schemas are equivalent cannot be checked in general.
  It also left output without `format` with no Shape at all, since it was then in no value
  of `format` (urcl-ezr).
- **`formats`, a map on the Action of the values of `format` it offers, with `format` left
  out of `flags`.** Dropped for `format` in `flags`: the objection to listing `format`
  there, that the Formats would be stated twice, fell away once Shapes were per exit
  status, and a separate map gave `format` rules of its own that an `enum` Flag already has
  (urcl-ezr).
- **The `default` of the `format` node, or the first of its `values`, stating a Format
  where `format` is not given.** Withdrawn: the order of `values` had a meaning no other
  `enum` has (urcl-ezr).
- **The Format nested inside the status, as OpenAPI does.** Rejected: with one Shape per
  exit status there is nothing per Format left to nest.
- **One Shape per Action, as Smithy has.** Smithy gives an operation one output shape and
  lists its errors apart, and puts the format in a protocol trait on the service. Rejected:
  what an Action prints differs by exit status, as on a rate limit.
- **A map of statuses at the root.** Rejected: what a status means depends on the Action.
- **A node of its own for the refusals given before an Action is found.** Rejected: OpenAPI
  has none either, and describing them on the Actions puts them where a Caller already reads
  the Action's other statuses (urcl-ezr).
- **Shape nodes of OpenURCL's own, built on the types of `OPENURCL.md`, section 3.6; a named
  subset of JSON Schema; Smithy's shape language.** Rejected for JSON Schema whole, which
  Callers, code generators and models already read. Its cost is the first consequence
  below.
- **What a status means given in place on each Action, not as a node, so that only its
  Shape can be shared, through the Shape's own `$ref`.** Dropped: a refusal described on
  many Actions then repeated its description on each, where a reference to one Status node
  states it once (urcl-ezr).

## Consequences

- Conformance of a Schema now leans on an outside specification, JSON Schema 2020-12, and
  one document holds two `$ref` rules, that of `OPENURCL.md`, section 4 in the tree and JSON
  Schema's inside a Shape, as an OpenAPI 3.1 document does.
- A tool that copies referenced values into one document has to rewrite the `$ref`s of the
  Shapes it moves, since each keeps the base of the file it was written in.
- One `shape` per exit status builds on the SHOULD that a CLI write the same data whichever
  Format is given ([`RESERVED-FLAGS.md`][reserved-flags], section 3.1), which is a SHOULD
  for `csv`, `text` and a CLI's own Formats, so a CLI whose Formats carry different data on
  one exit status cannot be described exactly by a Schema (urcl-ezr).

[reserved-flags]: https://github.com/mice-labs/urcl/blob/141e577a88e1cddb97d072b9d8c6d8819f11532bb6b72097bf87ef2d9a158846/RESERVED-FLAGS.md
