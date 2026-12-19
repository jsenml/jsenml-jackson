# `jsenml-jackson` - Agent Instructions

Jackson backends of JSenML: `jsenml-json-jackson`, `jsenml-cbor-jackson`.

`jsenml-jackson` is one of several JSenML repositories (`jsenml-api`, `jsenml-facade`, `jsenml-jackson`, `jsenml-jackson2`,
`jsenml-gson`, `jsenml-spring`) that consume each other as published artifacts.

## Design Rules

- Backends must produce identical output to the other backends (`jsenml-jackson2`, `jsenml-gson`). Shared behavior is
  tested by extending `AbstractSenml<Format>CodecTest`, copied with `RfcExamples` from the tests of `jsenml-facade` - put
  new shared behavior there and update the copies here, not in backend tests.
- Jackson (`tools.jackson`) only; the Jackson 2 backends are in `jsenml-jackson2`.
- No Java records in public API.

## Documentation

- `README.md` stays short: overview, installation and a few minimal use cases; the full documentation is in the wiki
  pages of `jsenml-api`, `jsenml-facade` and `jsenml-spring` (`docs/` folders). Update the affected pages there in the
  same change as the behavior they describe.

## Build

```shell
./gradlew  # default: spotlessApply build (preferred)
```

Upstream repositories are resolved from the local Maven repository only: run `./gradlew publishToMavenLocal` in them
before building this one, also after changing them. Upstream versions are in
`gradle/libs.versions.toml`.

Let `spotlessApply` handle all formatting - never format manually.

## Coding Rules

- Always use braces for `if`/`for`/`while`, even for single statements.
- No self-explaining comments - only add comments for non-obvious context.

## Test Conventions

- No `// given`, `// when`, `// then` section comments.
- Cover both positive and negative cases.
