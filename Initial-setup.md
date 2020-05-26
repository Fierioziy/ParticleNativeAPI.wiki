# How to use
### Include plugin jar as dependency in your Eclipse/IntelliJ project.
Include it as a reference jar, **do not include plugin's classes into Your plugin**.

Plugin's jar contains classes and documented source code
files which your IDE should automatically detect to display javadoc's hints.

Alternatively you can use Maven (from official Maven repository):
```xml
    <dependencies>
        <dependency>
            <groupId>com.github.fierioziy</groupId>
            <artifactId>ParticleNativeAPI</artifactId>
            <version>2.0.0</version>
            <scope>provided</scope>
        </dependency>

        <!-- other dependencies -->
    </dependencies>
```

### Initial setup
Include this plugin as dependency in your `plugin.yml` file.
```yaml
depend: [ParticleNativeAPI]
```

... or soft-dependency:
```yaml
soft-depend: [ParticleNativeAPI]
```

If you use it as dependency, obtain `ParticleNativeAPI` plugin instance.
```java
ParticleNativeAPI api = ParticleNativeAPI.getPlugin();
if (!api.isValid()) {
    // handle error
}
```

To use it as soft-dependency, you have to obtain plugin in a little other way:
```java
Plugin plugin = this.getServer().getPluginManager().getPlugin("ParticleNativeAPI");
if (plugin != null) {
    // you can safely cast plugin to ParticleNativeAPI plugin
    ParticleNativeAPI api = (ParticleNativeAPI) plugin;
    
    // ... or just directly access static getter
    api = ParticleNativeAPI.getPlugin();

    // of course, check if API successfully loaded
    if (!api.isValid()) {
        // handle error
    }
}
else {
    // handle plugin absence (and avoid referencing it)...
}
```

An `isValid` method is used to check if API has been properly generated.
Otherwise, you might get `IllegalStateException` on any API access if something
went wrong (for ex. Minecraft changed packet constructor).
