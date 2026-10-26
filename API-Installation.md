NpcAPI can be used in 2 common ways:

## 1) As a server plugin dependency (compileOnly/provided)

- You install **[NpcPlugin](https://modrinth.com/plugin/npc-plugin)** on the server.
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
  <version>3.6.2</version>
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
  compileOnly 'com.github.Eisi05:NpcApi:3.6.2'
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
  <version>3.6.2</version>
</dependency>
```

### Gradle

```gradle
repositories {
  mavenCentral()
  maven { url 'https://jitpack.io' }
}

dependencies {
  implementation 'com.github.Eisi05:NpcApi:3.6.2'
}
```

## Requirements

- Java 21+
- Spigot 1.20.6+ (NpcAPI contains multi-version wrapper logic)
