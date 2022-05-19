# Obtaining YamlConfiguration for use in your Project

There are multiple ways to obtain a copy of the YamlConfiguration library, depending on your use case:
- Add YamlConfiguration as a dependency to your project
- Build your own from source
- Download a pre-built `.jar` file

## Adding as a Dependency

To add YamlConfiguration as a dependency, you can use one of the following common methods (you can also use any alternative methods you see fit, these are just common ones):

**Maven:**<br />
Include the following in your `pom.xml` file:<br />
```
<repositories>
    <repository>
        <id>sonatype-repo</id>
        <url>https://oss.sonatype.org/content/repositories/releases/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>org.bspfsystems</groupId>
        <artifactId>yamlconfiguration</artifactId>
        <version>1.1.0</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

**Gradle:##<br />
Include the following in your `build.gradle` file:<br />
```
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/releases/"
    }
}

dependendies {
    include implementation("org.bspfsystems:yamlconfiguration:1.1.0")
}
```

## Build from Source

YamlConfiguration uses [Apache Maven](https://maven.apache.org/) to build and handle dependencies.

### Requirements

- Java Development Kit (JDK) 8 or higher (OpenJDK recommended)
- Git
- Apache Maven

### Compile/Build

Run the following commands to build the `.jar` file:
```
git clone https://github.com/bspfsystems/YamlConfiguration.git
cd YamlConfiguration/
mvn clean install
```

The `.jar` file will be located in the `target/` folder.

## Download

You can download the latest version of YamlConfiguration from [here](https://github.com/bspfsystems/YamlConfiguration/releases/lastest/).<br />
The latest version is 1.1.0.
