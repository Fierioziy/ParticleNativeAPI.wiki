### What is it
`ServerConnection` is a connection wrapper used to send packets and obtain other types of connection wrappers.

### How to get
You can obtain `ServerConnection` instance from `ParticleNativeAPI` using `getServerConnection` method:
```java
ParticleNativeAPI api = ParticleNativeAPI.getPlugin();

...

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

Currently, there is only one method that allows to create other connection wrappers.

Is is a method to wrap individual player's NMS `PlayerConnection`:
```java
PlayerConnection createPlayerConnection(Player player);
```

To know, when you might use it, read section about section about `PlayerConnection`.