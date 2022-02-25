Welcome to the `unnamed/inject` wiki

## Installation

Add our repository and the library dependency to your project using Maven
or Gradle *(recommended)*

### Gradle

```kotlin
repositories {
    maven("https://repo.unnamed.team/repository/unnamed-public/")
}

dependencies {
    implementation("team.unnamed:inject:1.0.0")
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>unnamed-public</id>
        <url>https://repo.unnamed.team/repository/unnamed-public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>team.unnamed</groupId>
        <artifactId>inject</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```