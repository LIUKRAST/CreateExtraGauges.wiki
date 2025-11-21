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
  implementation("net.liukrast:extra_gauges-${minecraft_version}:${extra_gauges_version}")
}
```

# NOTE!
Please specify in your mods.toml

**Obviously put forge instead of neoforge if you're modding in 1.20.1**

# NOTE!!
Extra gauges will soon not be an API anymore, but will be relying on another library mod for common create addon development utils which I'm developing with the team. Please specify in your mods that use or have compatibility with extra gauges that versions above and included 2.1.0 will not be supported. Do not worry, you won't need to do extra coding, but class names and packages might change. A full list of all changes will be provided to help reducing work on this process. 
To specify the incompatibility with 2.1.0+, you can simply use [Maven version range](https://maven.apache.org/enforcer/enforcer-rules/versionRanges.html). For this case, it will be: [firstVersionSupported,2.1.0) or [,2.1.0). Thanks for understanding ;)

