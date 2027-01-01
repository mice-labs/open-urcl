# OpenURCL

OpenURCL is one format for a Schema: a JSON document that describes the command lines of
one CLI that follows [URCL](https://github.com/mice-labs/urcl), and what its Actions print.
URCL allows any number of Schema formats and names none.

- [`OPENURCL.md`](OPENURCL.md): the format. Its links to URCL's documents are pinned to a
  urcl commit, named near the top.
- [`GLOSSARY.md`](GLOSSARY.md): the terms of OpenURCL. URCL's terms are in its own glossary.
- [`docs/adr/`](docs/adr/): why it is the way it is.

This repo was imported from urcl at commit 141e577, without its history. It holds only the
format, not any program that uses it.

Anyone may implement the format. This repo is licensed under [Apache-2.0](LICENSE).
