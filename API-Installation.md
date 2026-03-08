> [!WARNING]
> Version 2.0.x-beta is currently not stable, use at your own risk!
> Last stable version is **1.4.6**.

NpcAPI can be used in 2 common ways:

## 1) As a server plugin dependency (compileOnly/provided)

- You install **NpcPlugin** on the server.
- Your plugin depends on it.

### Maven

```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.Eisi05</groupId>
  <artifactId>NpcApi</artifactId>
  <version>2.0.3-beta</version>
  <scope>provided</scope>
</dependency>
```

### Gradle

```gradle
repositories {
  mavenCentral()
  maven { url 'https://jitpack.io' }
}

dependencies {
  compileOnly 'com.github.Eisi05:NpcApi:2.0.3-beta'
}
```

### `plugin.yml`

```yaml
depend: [NpcPlugin]
# or
soft-depend: [NpcPlugin]
```

## 2) Shading NpcAPI into your plugin

You include NpcAPI as a normal dependency and shade/relocate it into your jar.

- This is useful if you don’t want to require NpcPlugin separately.
- If you shade it, make sure you **don’t** end up with multiple copies across plugins.

### Maven

```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.Eisi05</groupId>
  <artifactId>NpcApi</artifactId>
  <version>2.0.3-beta</version>
</dependency>
```

### Gradle

```gradle
repositories {
  mavenCentral()
  maven { url 'https://jitpack.io' }
}

dependencies {
  implementation 'com.github.Eisi05:NpcApi:2.0.3-beta'
}
```

## Requirements

- Java 17+
- Spigot 1.17+ (NpcAPI contains multi-version wrapper logic)
