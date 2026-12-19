# JSenML Jackson

Jackson (`tools.jackson`) backends of the SenML JSON and CBOR representations: codecs registered as the provider
`jackson`, and Jackson modules that read and write `SenmlPack` and `SenmlRecord` with any mapper.

> These pages live in the [`docs/`][docs-folder] folder of the repository and are published to the wiki on every push
> to `main`. Edit them there - changes made directly in the wiki are overwritten on the next publish.

## Contents

- [Codecs and Modules](./Codecs-and-Modules.md) - codecs, backend selection, own mappers and Jackson modules.
- [Development](./Development.md) - building, conventions, CI, releasing and these docs.

## At a glance

- **Java:** 17+, JPMS modules, JSpecify nullness annotations
- **Dependencies:** Jackson, `jsenml-facade`
- **License:** Apache 2.0

[docs-folder]: https://github.com/jsenml/jsenml-jackson/tree/main/docs
