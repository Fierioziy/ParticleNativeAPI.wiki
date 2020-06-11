## What are they
Connection wrappers provide a layer between version-dependent Java code and your code compatible with Spigot/Bukkit API. 

They are used to send packets to player(s).

You can send ***any valid*** Minecraft Packet you pass to them, however we will be using them only to send particle packets. They accept `Object` parameter as a packet.

**You will** get `ClassCastException` is provided object is not Minecraft Packet.

## Main connection wrapper
The main connection wrapper is **`ServerConnection`**.

It is used to send packets and obtain other types of connection wrappers that **may have slightly** better performance depending of usage.

***

## ServerConnection
### How to get
You can obtain `ServerConnection` instance from `ParticleNativeAPI` using `getServerConnection` method:
```java
ParticleNativeAPI api = ParticleNativeAPI.getPlugin();

...

// this variable will be used in code examples below
ServerConnection serverConn = api.getServerConnection();
```

### How to use
There are few methods that allows to send packets to players:
```java
// sends packet to a player
void sendPacket(Player player, Object packet);

// sends packet to players in collection
void sendPacket(Collection<Player> players, Object packet);

// sends packet to all players in given radius around location
void sendPacket(Location loc, double radius, Object packet);
```

### When to use
If you are unsure about which connection wrapper to use, then **use this wrapper**.

It is fast and the most flexible wrapper because you can exactly choose to which player you want to send packet **without creating separate container** of target players.

You can just select players by a for-loop:
```java
Object packet = ...;
List<Players> players = ...;

for (Player player : players) {
    if (/* should send packet to this player */) {
        serverConn.sendPacket(player, packet);
    }
}
```

***

## PlayerConnection
### How to get
You can obtain `PlayerConnection` instance from `ServerConnection` using `getPlayerConnection` method:
```java
// those variables will be used in code examples below
ParticleNativeAPI api = ParticleNativeAPI.getPlugin();
ServerConnection serverConn = api.getServerConnection();

...

Player player = ...;
PlayerConnection playerConn = serverConn.getPlayerConnection(player);
```

### How to use
There is currently one method used to send packet to this player:
```java
// sends packet to this player
void sendPacket(Object packet);
```

### When to use
If you plan to send more than 4-5 packets to **one of Player** somewhere, then using this wrapper **may be slightly faster** than using `ServerConnection`.

It is better **not to** cache it long-term (for ex. in `HashMap/ArrayList` etc.) and any complications to do it anyways **will be** significantly slower than `ServerConnection`.

Example of proper usage:
```java
Particles_1_8 particles = api.getParticles_1_8();// example list
Player player = ...;

...

// you might want to use PlayerConnection because of repeated use (36 times)
PlayerConnection playerConn = serverConn.getPlayerConnection(player);

// example of drawing circle around player by FLAME particle
Location center = player.getLocation();
for (int i = 0; i < 360; i += 10) {
    double rad = Math.toRadians(i);

    // create circle point (FLAME) around player
    Packet packet = particles.FLAME().packet(true,
            center.getX() + Math.sin(rad),
            center.getY(),
            center.getZ() + Math.cos(rad)
    );

    // send it using PlayerConnection wrapper
    playerConn.sendPacket(packet);
}

```


Notice that `PlayerConnection` is accessed multiple times (36).