## Prerequisites

In order to use this framework you will need the following things up and running:

1. Java 8+
2. [JDA 4.4.x](https://github.com/DV8FromTheWorld/JDA#download)
3. SLF4J Implementation _not mandatory but recommended_

## Add the framework to your project

You can download the latest version [here](https://github.com/Kaktushose/jda-commands/releases/latest).

### Maven

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

```xml
<dependency>
    <groupId>com.github.Kaktushose</groupId>
    <artifactId>jda-commands</artifactId>
    <version>VERSION</version>
</dependency>
```

### Gradle

```groovy
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

```groovy
dependencies {
    implementation 'com.github.Kaktushose:jda-commands:VERSION'
}
```
