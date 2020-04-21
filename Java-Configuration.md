Java formatter configuration.

## Example

```sbt
lazy val root = (project in file("."))
  .settings(
    name := "Example",
    spotlessJava := JavaConfig(
      googleJavaFormat = GoogleJavaFormatConfig(version = "1.7"),
      removeUnusedImports = true,
      importOrder = Seq("java", "javax", "org", "com"),
    ),
  )
```

## Setting Key

`spotlessJava`: `JavaConfig`

## Description

This configuration accepts to embed [Formatter Common Configuration](./Formatter-Common-Configuration).

### Default `target`

`*.java` files that are under the project source directory.

## Items

### importOrder: Seq[String]
**Default Value**: no value

A seq of import order for java files.

### importOrderFile: File
**Default Value**: no value

A file that contains import order for java files.

### removeUnusedImports: Boolean
**Default Value**: `false`

A specifier of whether to remove unused imports or not.

### googleJavaFormat: GoogleJavaFormatConfig

**Default Value**: no value

#### Example

```sbt
googleJavaFormat = GoogleJavaFormatConfig(
  version = null,
  style = null,
)
```

#### Items

##### `version`: String

##### `style`: String

### eclipseJava: EclipseJavaConfig = null,
### licenseHeader: JavaLicenseStringHeaderConfig = null,
### licenseHeaderFile: JavaLicenseFileHeaderConfig = null,
