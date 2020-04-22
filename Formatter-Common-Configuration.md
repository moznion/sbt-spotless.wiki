Formatter Common Configuration is a configuration to embed into each formatter configuration.

## Example

```sbt
import net.moznion.sbt.spotless.config._

lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessJava := JavaConfig(
      paddedCell = false,
      lineEndings = null,
      encoding = null,
      exceptionPolicy = null,
      target = null,
      targetExclude = null,
      enabled = true,
    ),
  )
```

## Items

### `paddedCell`: Boolean

**Default value**: `false`

A specifier of whether to enable paddedCell mode or not. For more detail, please refer to the following doc: https://github.com/diffplug/spotless/blob/master/PADDEDCELL.md

### `lineEndings`: LineEnding

**Default value**: `LineEnding.UNIX`

Represents the line endings which should be written by the tool.

### `encoding`: Charset

**Default value**: Default charset of this Java VM

A character encoding that is used for code formatter.

### `exceptionPolicy`: FormatExceptionPolicy

**Default value**: `null` (i.e. `FormatExceptionPolicy.failOnlyOnError()`)

A policy for handling exceptions in the format.

### `target`: Seq[[Target](./Target)]

**Default value**: `null` (i.e. depends on formatter)

A seq of target files to check/format.

### `targetExclude`: Seq[[Target](./Target)]

**Default value**: empty Seq

seq of files to exclude from the target fo checking/formatting.

### `enabled`: Boolean

**Default value**: `true`

A specifier of whether to enable this formatter or not.
