Configurations for sbt-spotless

## example

### Format Java files by [google-java-format](https://github.com/google/google-java-format)

```sbt
lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessJava := JavaConfig(
      googleJavaFormat = GoogleJavaFormatConfig(version = "1.7")
    ),
  )
```

### Format Scala files by [scalafmt](https://scalameta.org/scalafmt/)

```sbt
```