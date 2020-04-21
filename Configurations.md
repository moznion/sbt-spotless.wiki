This page describes configurations for sbt-spotless.

## Example

### Format Java files by [google-java-format](https://github.com/google/google-java-format)

```sbt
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
lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessScala := ScalaConfig(
      scalafmt = ScalaFmtConfig(),
    ),
  )
```

## Data Type for Configuration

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
