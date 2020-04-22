Scala formatter configuration.

## Example

```sbt
lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessScala := ScalaConfig(
      scalafmt = ScalaFmtConfig(),
    ),
  )
```

## Setting Key

`spotlessScala`: `ScalaConfig`

## Description

This configuration accepts to embed [Formatter Common Configuration](./Formatter-Common-Configuration).

### Default `target`

`*.scala` files that are under the project source directory.

## Items

### `scalafmt`: ScalaFmtConfig

**Default Value**: no value

The formatter configuration for [Scalafmt](https://scalameta.org/scalafmt/).

#### Example

```sbt
scalafmt = ScalaFmtConfig(
  version = null,
  style = null,
)
```

#### Items

##### `version`: String

**default value**: depends on dependent Spotless version

The version of Eclipse jdt Formetter.

##### `configFile`: File

**default value**: empty

Configuration file for scalafmt.
