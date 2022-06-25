This is a minimal example of API usage:
```java
public class PluginName extends JavaPlugin {

   // cache particles list for later use
   private Particles_1_8 particles;

   @Override
   public void onEnable() {
       // check if everything is fine
       if (!ParticleNativePlugin.isValid()) {
           getLogger().log(Level.SEVERE, "Error occurred while loading dependency.");
           this.setEnabled(false);
           return;
       }
       
       // get API
       ParticleNativeAPI api = ParticleNativePlugin.getAPI();

       // choose particles lists you want to use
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
       particles.sendPacket(loc, 30D, packet);

       return true;
   }
}
```

Let's break it down to single steps.
1. `onEnable()`
    - check if API successfully loaded
    - store `Particles_1_8` in field for later usage
    - `Particles_1_8` is one of particles lists used to create packets representing selected particles created using this list
    - it is also used to send those packets to selected users
2. `onCommand(...)`
    - handle `somecmd` command as an example
        -  we capture `Player` associated with this command call
    - get `FLAME` particle type from `particles`
    - invoke `packet` method on `FLAME` which gives us particle packet as `Object`  
        - it returns `Object` because it is real NMS particle packet returned and we can't reference it directly  
    - send this packet to all players within 30 blocks of desired location