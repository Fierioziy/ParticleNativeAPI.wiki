### What are they
Connection wrappers provide a layer between version-dependent Java code and your code compatible with Spigot/Bukkit API. 

They are used to send packets to player(s).

### Main connection wrapper
The main connection wrapper is `ServerConnection`.

It is used to send packets and obtain other types of connection wrappers that might have better performance depending of usage.