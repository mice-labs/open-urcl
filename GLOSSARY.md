# OpenURCL

A format for a Schema, which describes the command lines of one CLI and what its Actions
print. It is built on URCL, and URCL's terms (Schema, Action, Path, Collection, Member, Id,
Segment, Flag, Reserved Flag, Format, Resolved Format, Conforming and the rest) are defined
in [urcl's glossary][urcl-glossary], not copied here.

## Language

**OpenURCL**:
The format for a Schema that `OPENURCL.md` defines, which also describes what Actions print.
It is one format among any number.
_Avoid_: OpenCLI, URCL Schema format, the Schema format

**Conforming**:
Of a Schema in OpenURCL: meeting every rule of `OPENURCL.md`, section 5. Of a Shape: meeting
the rules of section 3.8 there. Of anything else, such as a command line or a CLI, the word
has the meaning urcl's glossary gives it.
_Avoid_: compliant, valid

**Label**:
The word a Schema in OpenURCL gives to the Ids at one position in a Path, such as `owner`
for `bob` in `inbox bob`.
_Avoid_: name, parameter, variable

**Shape**:
In OpenURCL, a description of the data standard output carries on an exit status, whole or,
under `jsonl` and `csv`, a line or a row at a time, written as a JSON Schema.
_Avoid_: schema (alone), type, model

**Status node**:
The part of a Schema in OpenURCL that says what one exit status of an Action means, or under
`default` what every status the Action does not list means, and can give Shapes; a
reference can give one on many Actions.
_Avoid_: response, status code

[urcl-glossary]: https://github.com/mice-labs/urcl/blob/141e577a88e1cddb97d072b9d8c6d8819f11532bb6b72097bf87ef2d9a158846/GLOSSARY.md
