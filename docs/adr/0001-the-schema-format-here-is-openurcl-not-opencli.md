---
status: accepted
---

# The Schema format of this repo is OpenURCL, not OpenCLI

Originally urcl ADR 0010, imported from urcl commit 141e577.

A Schema can be in any format ([urcl ADR 0008][urcl-adr-0008]), so the one this repo
defines needs a name of its own, one that does not read as the only format for URCL. It is
to URCL what OpenAPI is to HTTP, which suggests OpenCLI. But OpenCLI is already the name of
other formats that describe a CLI, and those cover any CLI, with its arguments, aliases and
subcommands, where this one describes only URCL command lines. So it is called OpenURCL: the
name keeps the parallel with OpenAPI and says what the format describes (urcl-ku0).

OpenURCL is defined in `OPENURCL.md`, and the root field `openurcl` of a Schema states its
version, which is a version of OpenURCL and not of URCL. Whether the Specification gets a
version is still open (urcl-ypp).

## Considered options

- **OpenCLI anyway.** Rejected because a document said to be in OpenCLI could then be in any
  of several formats that do not agree: that of Spectre.Console (`spectreconsole/open-cli`),
  which its library already writes, that of `bcdxn/opencli`, or this one.
- **OpenCLI by agreement with Spectre.Console.** Rejected because its format describes any
  CLI and this one relies on URCL's Paths and Actions, so one of the two would have to give
  up what it is for.
- **Keep the name URCL Schema format.** Rejected because it reads as the one format for
  URCL, which urcl ADR 0008 says there is not.
- **A repo of its own now.** Rejected at the time, in urcl, because a change to URCL would
  often be a change in two repos, with nothing yet gained from the split. The amendment
  below records that it has since moved.

## Consequences

- Only the name, the file name and the root field change. A Schema that conformed conforms
  again once its field `urcl-schema` is renamed `openurcl`; the version stays `"0.1"`.
- Label, Shape and Status node are OpenURCL's terms, and are defined in this repo's
  `GLOSSARY.md` beside OpenURCL.
- A document in one of the OpenCLI formats is not one in OpenURCL. Whether it is a Schema
  depends on whether it describes command lines for one CLI, as for any format.

## Amendments

- 2027-01-01: OpenURCL moved from urcl to this repo, as of urcl commit 141e577, with no
  history carried over (open-urcl-8zb). The decision text above no longer says it stays in
  urcl for now. The reasons: room for tooling and a CLI specific to OpenURCL, and to make
  way for a second Schema format, defined in Smithy, which gets a repo of its own. The
  name, the file name and the root field `openurcl` are unchanged, and `openurcl` stays
  `"0.1"`. Label, Shape and Status node, which urcl's glossary kept under a heading for
  OpenURCL, are defined in this repo's `GLOSSARY.md` instead. The links from `OPENURCL.md`
  to URCL's documents are pinned to that commit until the Specification gets a version
  (urcl-ypp).
- 2027-01-02: the links from `OPENURCL.md` and `GLOSSARY.md` to URCL's documents are now
  pinned to urcl commit 6ae8f12, and move when OpenURCL follows a change in urcl, without
  waiting for the Specification to get a version. At that commit a command line includes the
  program, the tokens after it are the Arguments, and the term Parse is gone
  (open-urcl-rqn). The ADRs here were written with "command line" meaning the Arguments;
  their decisions hold as they are, and their own links stay on 141e577, the commit they
  were imported from. The same Schemas conform and describe the same Arguments, so
  `openurcl` stays `"0.1"`.

[urcl-adr-0008]: https://github.com/mice-labs/urcl/blob/141e577a88e1cddb97d072b9d8c6d8819f11532bb6b72097bf87ef2d9a158846/docs/adr/0008-a-schema-can-be-in-any-format.md
