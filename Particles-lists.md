### What are they
Particles lists provide a layer between version-dependent Java code and your code compatible with Spigot/Bukkit API. 

They are used to select particle type and use it to create particle packet.

### How to get
You can obtain certain particles list from `ParticleNativeAPI` using `getParticles` related methods:
```java
ParticleNativeAPI api = ParticleNativeAPI.getPlugin();

...
// those variables will be used in code examples below
Particles_1_8 particles_1_8 = api.getParticles_1_8();
Particles_1_13 particles_1_13 = api.getParticles_1_13();
// future lists
```

### How to use
There are many getter methods for obtaining certain particle type. Simply look for a particle type that interest you and invoke a getter method for it like so:
```java
someParticlesList.PARTICLE_NAME();
```

TODO