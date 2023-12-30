# Change log
Here you can read latests and archived updates

## Update v0.3.1
* We have added a new mechanic when trying to go to The End, more you can read [here](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Mechanics#the-end-portal).
* We have fixed a problem that occurred when repairing Sacrifice Dagger.
* We have fixed the problem related to crafting custom items, while there was a problem related to porting a package from an older to a newer version. All custom scrafted items on older versions are no longer.

## Update v0.3.0
* Major Changes:
  * We ported the package from version 1.19.x to 1.19.x-1.20.x and updated the plugins.
  * ~~We encountered a problem in the ViaVersions plugin and there was a limitation to the server entry version to 1.20.4.~~
  * **(Extra patch)** We managed to fix the problem occurring with the problem in the ViaVersions plugin.
* Side Changes:
  * We fixed an issue occurring during damage by darkness related to not taking damage when one person on the server is in creative mode.

## Update v0.2.3
* Major Changes:
  * We added new enemy, it appears randomly every **3 minutes** with a chance of **7.5%**. You can read more [here](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Mechanics#changed-enemies)
  * We fixed major problem with taking damage by darkness, for now everything works.
  * We changed a few mobs, by changing drops and health. You can read more [here](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Mechanics#changed-enemies)
  * We changed crafting recipe of a [Sacrifice Dagger](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Craftings#sacrifice-dagger)
  * We have idea to implement Diamond and Netherite items
* Side Changes:
  * We changed name color to a [Sacrifice Dagger](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Craftings#sacrifice-dagger)

## Update v0.2.2
(Extra patch 1)
* Major Changes:
  * We have added new recipes for new items **Heart**, **Soul Vial**, **Empty Soul Vial**, **Sacrifice Dagger**, **Diamond Nugget**. You can read more using **/recipes** command or click [here](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Craftings#custom-items)
  * We added new 2 drops from entites **Wild Soul**, **Heart Chunk**. You can read more [here](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Mechanics#changed-enemies)
* Side Changes:
  * We added texture pack to server
  * We spotted a few errors with Charlie's revenge mechanic, in next update this error will be fixed.
  * We think about add new type of enemy. The enemy will create problems and disturbances during different activity.

## Update v0.2.1
We've fixed a few annoying bugs
* Side Changes:
  * We have fixed the problem that occurs when non-operator players use the command **/recipes** - From now on, everything works properly
  * We have removed the instant removal of the [Darkness](https://minecraft.fandom.com/wiki/Darkness) effect when coming out of darkness for cosmetic reasons

## Update v0.2
We've added quite a few new changes as well as rebuilding some mechanics
* Major Changes:
  * We added **/recipes** command, all custom recipes are available there - The command is available to all players and has no permissions.
  * We added recipe for **Totem of Undying**.
  * We have changed the mechanics of receiving damage from darkness. From now on, at **light level 7 to 8** there is a warning, from **light level 6** the player will receive damage changed from **1 damage** to **1.5 damage**
  * We fixed the bug with interactions, from now on everything works.
  * We fixed the bug with crafting, from now on everything works
* Side Changes:
  * We are thinking about further work on the texture pack
  * We have changed the time penalty after death from **5 minutes** to **30 minutes**.

## Update v0.1.1
We have changed a bit the operation of some things
* Major Changes:
  * We added the **/recipes** command, it is only available to operators. Aliases: **/craftings**, **/recipe**, **/crafts**.
  * We have fixed the problem of receiving damage through darkness, from now on holding the torch in the off hand has been fixed.
  * Receiving health with the **Ripped Heart** item has been temporarily disabled with this due to a bug in the code.
  * We have changed the color of Crystal and Infused Crystal items for visual reasons*.
  * We are working on improving the /recipes command.  
* Side Changes:
  * *We are thinking about add custom texture pack to server.

## Update v0.1
The package has been released, with basic features. 
* Major Changes:
  * We have added new command **/updates** where you can read all changes to plugin and server pack. Aliases: **/changelog**.
  * We have removed folowing commands **/zdrowie**, **/daj**, **/sprawdz** - These commands were used early in the development of the pack.
  * We have changed behavior of the **/debug** command, it is only available to operators.
  * We have changed command **/zdrowie** to **/sethealth**. When used, it adds health to the chosen target: **/sethealt (value) <target nick name>**. Max health is 30. Command is only available to operators. 
  * We are thinking about adding more recipes and features.
* Side Changes:
  * We have added new items **Ripped Heart**, **Crystal**, **Infused Crystal** & **Saddle** - You can read more about craftings [here](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/craftings).