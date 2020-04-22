Groovy formatter configuration.

## Example

```sbt
import net.moznion.sbt.spotless.config._

lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessGroovy := GroovyConfig(
      grEclipse = GrEclipseConfig(),
    ),
  )
```

## Setting Key

`spotlessGroovy`: `GroovyConfig`

## Description

This configuration accepts to embed [Formatter Common Configuration](./Formatter-Common-Configuration).

### Default `target`

`${baseDir}/**/*.groovy`

## Items

### `grEclipse`: GrEclipseConfig

**Default Value**: no value

The formatter configuration for Groovy-Eclipse.

#### Example

```sbt
grEclipse = GrEclipseConfig(
  version = null,
  configFiles = null,
)
```

#### Items

##### `version`: String

**default value**: depends on dependent Spotless version

The version of Groovy-Eclipse.

Supported versions are on the following: https://github.com/diffplug/spotless/tree/master/lib-extra/src/main/resources/com/diffplug/spotless/extra/groovy_eclipse_formatter

##### `configFiles`: Seq[Files]

**default value**: empty list

Configuration files for Groovy Eclipse Formatter.

### `importOrder`: Seq[String]
**Default Value**: no value

A seq of import order for groovy files.

### `importOrderFile`: File
**Default Value**: no value

A file that contains import order for groovy files.

### `licenseHeader`: JavaLicenseStringHeaderConfig

**default value**: null

License header string to prefix a that before the package statement.

### `licenseHeaderFile`: JavaLicenseFileHeaderConfig

**default value**: null

License header file to prefix a that before the package statement.