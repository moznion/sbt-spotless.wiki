SQL formatter configuration.

## Example

```sbt
lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessSql := SqlConfig(
      dbeaver = null,
    ),
  )
```

## Setting Key

`spotlessSql`: `SqlConfig`

## Description

This configuration accepts to embed [Formatter Common Configuration](./Formatter-Common-Configuration).

### Default `target`

`${baseDir}/**/*.sql`

## Items

### `dbeaver`: DBeaverConfig
**Default Value**: no value

Configuration for [DBeaver](https://dbeaver.io/) to format/check the SQL files.

#### Example

```sbt
dbeaver = DBeaverConfig(
  configFiles = null
),
```

#### Items

##### `configFiles`: Seq[File]
**Default Value**: empty list

Configuration files for DBeaver.
