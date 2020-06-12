This is a minimal example of API usage:

```java
public class PluginName extends JavaPlugin {

   // cache ServerConnection for later use
   private ServerConnection serverConn;

   // cache particle list for later use
   private Particles_1_8 particles;

   @Override
   public void onEnable() {
       // get API's instance
       ParticleNativeAPI api = ParticleNativeAPI.getPlugin();

       // check if everything is fine
       if (!api.isValid()) {
           getLogger().log(Level.SEVERE, "Error occured while loading dependency.");
           this.setEnabled(false);
           return;
       }

       // cache api objects
       serverConn = api.getServerConnection();
       particles = api.getParticles_1_8();
   }

   // example usage
   @Override
   public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
       if (!command.getName().equalsIgnoreCase("somecmd")) return true;

       if (!(sender instanceof Player)) {
           sender.sendMessage(ChatColor.RED + "You must be player to use this command!");
           return true;
       }

       Player pSender = (Player) sender;
       Location loc = pSender.getLocation();

       // create a particle packet
       Object packet = particles.FLAME().packet(true, loc);

       // send this packet to all players within 30 blocks
       serverConn.sendPacket(loc, 30D, packet);

       return true;
   }
}
```
Let's break it down to single steps.

- First, in an `onEnable` method, we check if API successfully loaded and then store `ServerConnection` and `Particles_1_8` instances in field for later usage.
- `Particles_1_8` is one of particles lists used to create packets representing selected particles created using this list.
- `ServerConnection` is used to send such created packets to selected players.
- In a `onCommand` method, there is handled `somecmd` command as an example. We capture `Player` associated with this command call.
- Next, we want to spawn `FLAME` particle under player's feet. To do so, we use player's location.
- By using `Particles_1_8` from field, we select `FLAME` particle and create a particle packet using `packet` method passing particle location as a method parameter.
- Notice, that it returns `Object` because it is real NMS particle packet returned and we can't reference it directly.
- Finally, we send this packet using `ServerConnection` passing location, radius and a packet to send. All players within radius around location will see this particle.