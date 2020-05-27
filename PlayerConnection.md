### What is it
`PlayerConnection` is a connection wrapper used to send packets to certain selected player.

### How to get
You can obtain `PlayerConnection` instance from `ServerConnection` using `getPlayerConnection` method:
```java
ParticleNativeAPI api = ParticleNativeAPI.getPlugin();
ServerConnection serverConn = api.getServerConnection();

...

Player player = ...;
PlayerConnection playerConn = serverConn.getPlayerConnection(player);
```

### How to use
There are currently one method used to send packet to this player:
```java
// sends packet to this player
void sendPacket(Object packet);
```

### When to use it
If you plan to send more than 4-5 packets to one of Players somewhere, then using this wrapper will be more beneficial (faster) than using `ServerConnection` due to caching NMS PlayerConnection directly in field.

It is better **not to** cache it long-term (for ex.
in `HashMap/ArrayList` etc.) and any complications to do it
anyways **will be** significantly slower than `ServerConnection`.

Example of proper usage:
```java
// ServerConnection and Particles_1_8 obtained from ParticleNativeAPI
// you can read about particles lists in proper wiki section
ServerConnection serverConn = ...;
Particles_1_8 particles = ...;

// you will mostly use it for one player
Player player = ...;

...

// use PlayerConnection because of repeated use (36 times)
PlayerConnection playerConn = serverConn.getPlayerConnection(player);

for (int i = 0; i < 360; i += 10) {
    Location center = player.getLocation();
    double rad = Math.toRadians(i);

    // create circle point (FLAME) around player
    Packet packet = particles.FLAME().packet(true,
            center.getX() + Math.sin(rad),
            center.getY(),
            center.getZ() + Math.cos(rad)
    );

    // send it using cached NMS PlayerConnection
    playerConn.sendPacket(packet);
}

```

Notice that `PlayerConnection` is accessed multiple times (36).

In future, I plan to add something like `MultiPlayerConnection` to allow such optimization be made for `Collection` of players.