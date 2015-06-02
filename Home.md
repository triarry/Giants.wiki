## Killer Bunnies; Permissions, Configuration, and Commands
A Minecraft/Bukkit plugin made by triarry, main source code by Mammothskier

[triarry's GitHub](https://github.com/triarry/Killer_Bunnies)

#### Last updated for Killer Bunnies 1.0.0

## Main Permissions:

<pre><code>permissions:
    bunnies.*:
        description: Gives all permissions.
        default: false
        children:
            bunnies.reload: true
            bunnies.debug: true
            bunnies.spawn: true
            bunnies.version: true
    bunnies.reload:
        description: Reloads the config file.
        default: false
    bunnies.debug:
        description: Shows Debug messages.
        default: false
    bunnies.spawn:
        description: Spawns a Giant at the given location.
        default: false
    bunnies.version:
        description: Displays the version of the plugin running on the server.
        default: false</code></pre>

## Config bunny.yml
<pre><code>Bunny Configuration:
  Spawn Settings:
    Chance: 15
    Worlds:
    - New_Hampton
    - New_Hampton_nether
    - Rebel_Base_Test
  Bunny Stats:
    Health: 10
    Experience: 5</code></pre>
## Commands

* /bunnies spawn bunny - Spawn a killer bunny on top of you.
* /bunnies spawn bunny (x) (y) (z) - Spawn a killer bunny at the coordinates.
* /bunnies reload - reload the config
* /bunnies debug - show debug info
* /bunnies version - show version info