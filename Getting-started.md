### Including core API classes directly to project
You can directly include content of `ParticleNativeAPI-core-sources.jar` to Your project (and refactor API
package to Your package). I've tried to structure code in a way
that should make it possible, however, I do not support doing this.

Use Maven (with shade plugin) to seamlessly include core API (from official Maven repository).

Example including and shading:
```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.2.3</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>

                        <configuration>
                            <!-- replace shaded version with main artifact -->
                            <shadedArtifactAttached>false</shadedArtifactAttached>

                            <!-- relocate API classes to avoid same-classpath-conflicts -->
                            <!-- with other plugins using this core API -->
                            <relocations>
                                <relocation>
                                    <pattern>com.github.fierioziy.particlenativeapi</pattern>
                                    <shadedPattern>me.yourpluginpackage.particleapi</shadedPattern>
                                </relocation>
                            </relocations>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            
            <!--  other plugins ... -->
        </plugins>
        
        <!-- other build config ... -->
    </build>
    <dependencies>
        <dependency>
            <groupId>com.github.fierioziy.particlenativeapi</groupId>
            <artifactId>ParticleNativeAPI-core</artifactId>
            <version>3.3.0</version>
            <scope>compile</scope>
        </dependency>

        <!-- other dependencies -->
    </dependencies>
```

Use `loadAPI` method to generate API using Your plugin's instance:
```java
try {
    ParticleNativeAPI api = ParticleNativeCore.loadAPI(this);
} catch (ParticleException e) {// optional runtime exception catch
    // handle error
}
```

You can use this instance as you would normally use API using plugin reference.

Note that `loadAPI` IS NOT a simple getter (like `getAPI` 
from `ParticleNativePlugin` is).

**It generates API classes implementation on a call.**
It is better to load it once, when Your plugin loads.

### Including plugin jar as dependency in your Eclipse/IntelliJ project.
Include it as a reference jar, **do not include plugin classes into Your plugin**.
Read below sections about core module if you want to do so.

Plugin's jars contains classes and documented source code
files which your IDE should automatically detect to display javadoc's hints.

Alternatively you can use Maven (from official Maven repository):
```xml
    <dependencies>
        <dependency>
            <groupId>com.github.fierioziy.particlenativeapi</groupId>
            <artifactId>ParticleNativeAPI-plugin</artifactId>
            <version>3.3.0</version>
            <scope>provided</scope>
        </dependency>

        <!-- other dependencies -->
    </dependencies>
```

Include this plugin as dependency in your `plugin.yml` file.
```yaml
depend: [ParticleNativeAPI]
```

... or soft-dependency:
```yaml
soft-depend: [ParticleNativeAPI]
```

If you use it as dependency, use `isValid` method 
to check if API has been properly generated.
```java
if (!ParticleNativePlugin.isValid()) {
    // handle error
}

// everything is fine, get API
ParticleNativeAPI api = ParticleNativePlugin.getAPI();
```

To use it as soft-dependency, you have to obtain a plugin in a little other way:
```java
Plugin plugin = this.getServer().getPluginManager().getPlugin("ParticleNativeAPI");
if (plugin != null) {
    // you can safely check ParticleNativePlugin plugin
    if (!ParticleNativePlugin.isValid()) {
        // handle error
    }
    
    // everything is fine, get API
    ParticleNativeAPI api = ParticleNativePlugin.getAPI();
}
else {
    // handle plugin absence (and avoid referencing it!) ...
}
```

An `isValid` method is used to check if API has been properly generated.
Otherwise, you might get `ParticleException` on any API access if something
went wrong (for ex. Minecraft changed packet constructor).