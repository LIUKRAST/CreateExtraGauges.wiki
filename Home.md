## Installation

To begin using the mod, add our maven in your repositories

```gradle
repositories {
  maven { url = "https://maven.liukrast.net/" }
}
```

then proceed to add the mod in your dependencies

```gradle
dependencies {
  implementation("net.liukrast:extra_gauges-neoforge-${minecraft_version}:${extra_gauges_version}")
}
```

**Obviously put forge instead of neoforge if you're modding in 1.20.1**

