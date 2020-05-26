### What is it
`ServerConnection` is a connection wrapper used to send packets and obtain other types of connection wrappers.

### How to get
You can obtain `ServerConnection` instance from `ParticleNativeAPI` plugin instance using `getServerConnection` method:
```java
ParticleNativeAPI api = ParticleNativeAPI.getPlugin();

...

ServerConnection serverConn = api.getServerConnection();
```

### How to use
The main method you will use is `sendPacket` which send provided packet object to a player. This method internally will look something like this:
```java
void sendPacket(Player player, Object packet) {
    ((CraftPlayer) player).getHandle().playerConnection
            .sendPacket((Packet) packet);
}
```
There are also other methods that send packet to player(s) and they do it in exact same way.