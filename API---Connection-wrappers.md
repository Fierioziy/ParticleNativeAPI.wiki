### What are they
Connection wrappers provide a layer between version-dependent Java code and your code compatible with Spigot/Bukkit API.

It is done by providing methods to send packets that are overriden by dynamically generated instances of those interfaces so, ideally, you won't have to reference NMS and OBC yourself.

### Main connection wrapper
The main connection wrapper is `ServerConnection`.

It is used to send packets and obtain other types of connection wrappers that might have better performance depending of usage.