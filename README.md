<h1 align="center">JSenML Jackson</h1>

<p align="center">
  <a href="https://github.com/jsenml/jsenml-jackson/actions/workflows/ci.yml"><img src="https://github.com/jsenml/jsenml-jackson/actions/workflows/ci.yml/badge.svg" alt="Build Status"></a>
  <a href="https://central.sonatype.com/artifact/io.github.jsenml/jsenml-json-jackson"><img src="https://img.shields.io/maven-central/v/io.github.jsenml/jsenml-json-jackson" alt="Sonatype"></a>
  <a href="https://github.com/jsenml/jsenml-jackson/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-green" alt="License"></a>
</p>

Jackson (`tools.jackson`) backends of [JSenML](https://github.com/jsenml), registered as provider `jackson` with
the highest priority, so they are the default when several backends are present. Each codec can be created with your own
mapper, e.g. `new JacksonSenmlJsonCodec(myJsonMapper)`, which is not modified. See
[Codecs and Backends](https://github.com/jsenml/jsenml-facade/wiki/Codecs-and-Backends).

Full documentation - codecs, modules and development - lives in [`docs/`](docs) and is published to the
[wiki](https://github.com/jsenml/jsenml-jackson/wiki).

## Encode and decode

The backend is found by the entry points of `jsenml-facade`. When no other backend is present, `jsonCodec()` and
`cborCodec()` return its codecs:

```java
String json = SenmlJson.toJson(pack);
SenmlPack fromJson = SenmlJson.fromJson(json);

byte[] cbor = SenmlCbor.toCbor(pack);
SenmlPack fromCbor = SenmlCbor.fromCbor(cbor);

SenmlJsonCodec codec = SenmlJson.jsonCodec();

// or select it by name
SenmlJsonCodec named = SenmlJson.jsonCodec("jackson");
```

## Your own mappers

```java
SenmlJsonCodec json = new JacksonSenmlJsonCodec(myJsonMapper);
SenmlCborCodec cbor = new JacksonSenmlCborCodec(myCborMapper);

// or register the modules on mappers used for your own types
JsonMapper jsonMapper = JsonMapper.builder().addModule(new SenmlJsonJacksonModule()).build();
CBORMapper cborMapper = CBORMapper.builder().addModule(new SenmlCborJacksonModule()).build();
```

Only `SenmlJsonJacksonModule` is discovered by `findAndAddModules()`: each representation needs its own module on its
own mapper, and a JSON module registered on a CBOR mapper would write the wrong representation.

## `jsenml-json-jackson`

`JacksonSenmlJsonCodec` and `SenmlJsonJacksonModule`, also discovered by `findAndAddModules()`.

## `jsenml-cbor-jackson`

`JacksonSenmlCborCodec` and `SenmlCborJacksonModule`, writing registered labels as integer keys and the data value as a
byte string. The module is not discovered by `findAndAddModules()`; register it on CBOR mappers only.

## Installation

Gradle:

```kotlin
dependencies {
    implementation("io.github.jsenml:jsenml-json-jackson:<version>")
}
```

Maven:

```xml
<dependency>
  <groupId>io.github.jsenml</groupId>
  <artifactId>jsenml-json-jackson</artifactId>
  <version>${jsenml-jackson.version}</version>
</dependency>
```

The `io.github.jsenml:jsenml-cbor-jackson` module is added the same way.

## Building

```shell
./gradlew  # spotlessApply build
```

Licensed under the [Apache License 2.0](LICENSE).
