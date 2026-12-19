# Codecs and Modules

Each representation has its own module with a codec and a Jackson module.

| Module | Codec | Jackson module |
|--------|-------|----------------|
| `jsenml-json-jackson` | `JacksonSenmlJsonCodec` | `SenmlJsonJacksonModule` |
| `jsenml-cbor-jackson` | `JacksonSenmlCborCodec` | `SenmlCborJacksonModule` |

## Backend selection

The codecs are registered as the provider `jackson` with priority 5000. Select it by name:

```java
SenmlJsonCodec json = SenmlJson.jsonCodec("jackson");
SenmlCborCodec cbor = SenmlCbor.cborCodec("jackson");
```

or leave the choice to the entry points, which use the provider with the highest priority.

## Own mappers

A codec created with a mapper registers the SenML module on a derived mapper, so the given one is not modified:

```java
SenmlJsonCodec json = new JacksonSenmlJsonCodec(myJsonMapper);
SenmlCborCodec cbor = new JacksonSenmlCborCodec(myCborMapper);
```

To read and write packs inside your own types, register the module on your mapper:

```java
JsonMapper jsonMapper = JsonMapper.builder().addModule(new SenmlJsonJacksonModule()).build();
CBORMapper cborMapper = CBORMapper.builder().addModule(new SenmlCborJacksonModule()).build();
```

Only `SenmlJsonJacksonModule` is discovered by `findAndAddModules()`. Each representation needs its own module on its
own mapper, and a JSON module registered on a CBOR mapper would write the wrong representation.

## Representations

- **JSON:** labels as text keys, numbers without trailing zeros, the data value as an unpadded base64url string.
- **CBOR:** registered labels as integer keys, numbers in their most compact exact form, the data value as a byte string
  and extensions under text-string keys.

Both follow the rules of [RFC 8428](https://www.rfc-editor.org/rfc/rfc8428), described in the
[JSenML Facade wiki](https://github.com/jsenml/jsenml-facade/wiki/Representations).
