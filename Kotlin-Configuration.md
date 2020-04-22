Kotlin formatter configuration.

## Example

```sbt
import net.moznion.sbt.spotless.config._

lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessKotlin := KotlinConfig(
      ktlintConfig = KtlintConfig(),
    ),
  )
```

## Setting Key

`spotlessKotlin`: `KotlinConfig`

## Description

This configuration accepts to embed [Formatter Common Configuration](./Formatter-Common-Configuration).

### Default `target`

- `${baseDir}/**/*.kt`
- `${baseDir}/**/*.ktm`
- `${baseDir}/**/*.kts`

## Items

### `ktlint`: KtlintConfig

**Default Value**: no value

The formatter configuration for [https://github.com/pinterest/ktlint](https://github.com/pinterest/ktlint).

#### Example

```sbt
ktlint = KtlintConfig(
  version = null,
  userData = null,
)
```

#### Items

##### `version`: String

**default value**: depends on dependent Spotless version

The version of ktlint.

##### `userData`: Map[String, String]

**default value**: empty

Configuration key-value pairs for ktlint.

### `licenseHeader`: KotlinLicenseStringHeaderConfig

**default value**: null

License header string to prefix a that before the package statement.

**default value**: 

### `licenseHeaderFile`: KotlinLicenseFileHeaderConfig

**default value**: null

License header file to prefix a that before the package statement.