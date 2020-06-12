## General approach
First, you should obtain a desired particles list which you will use to create particle packets. To send them, you should get `ServerConnection` to be able to send those packets.

You can obtain them from `ParticleNativeAPI` anytime with simple getters (they just obtain them from plugin's field).

Then, a general way of spawning particle(s) is made with two steps:
- select particle type using particles list and use`packet` related methods to create packet
- send it using connection wrapper

It will look roughly like this:
```java
Object packet = someParticlesList.PARTICLE_NAME().packet(...);
someConnectionWrapper.sendPacket(..., packet);
```

The best order to create particles is:
- create particle packet
- send it to player(s)

**It is better to use an existing packet to send it to many players** instead of creating new, same packet, with same algorithm, for every player.