This page describes configurations for sbt-spotless.

## Example

### Format Java files by [google-java-format](https://github.com/google/google-java-format)

```sbt
import net.moznion.sbt.spotless.config._

lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessJava := JavaConfig(
      googleJavaFormat = GoogleJavaFormatConfig()
    ),
  )
```

### Format Scala files by [scalafmt](https://scalameta.org/scalafmt/)

```sbt
import net.moznion.sbt.spotless.config._

lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessScala := ScalaConfig(
      scalafmt = ScalaFmtConfig(),
    ),
  )
```

## Data Types for Configuration

- [Target](./Target-Type)

## Detailed Configurations

- [Plugin Configuration](./Plugin-Configuration)
- [Formatter Common Configuration](./Formatter-Common-Configuration)
- [Java](./Java-Configuration)
- [Scala](./Scala-Configuration)
- [Kotlin](./Kotlin-Configuration)
- [Groovy](./Groovy-Configuration)
- [cpp](./cpp-Configuration)
- [SQL](./SQL-Configuration)
