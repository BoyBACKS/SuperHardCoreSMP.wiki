# Super HardCoreSMP
Super HardCore SMP is a self-made server pack for fans of survival and hardcore mode, it has extensive mechanics to make gameplay more difficult while maintaining the fun of playing.

## Game mechanics
In the pack, all gameplay mechanics are directly coded in a self-made plugin. Examples of gameplay mechanics are:
* Receiving damage from darkness.
* Increased health of some enemies.
* Additional vanilla item recipes.
* Custom items and recipes.

You can read more [here](https://github.com/BoyBACKS/SuperHardCoreSMP/wiki/Mechanics)
## Installation
Use the command `git clone https://github.com/BoyBACKS/SuperHardCoreSMP` to install the package*. 

By default, two files `start.bat` and `start.sh` are added. You should enable the correct file depending on the system the server is on. The default amount of memory allocated under server startup is 4GB (4096M). You can change it depending on your needs. For example, `java -Xms8192M -Xmx8192M -XX:+UseG1GC` to assign 8GB to the server. 

The settings of the files inside the pack have been optimized, the pack works smoothly on Raspberry Pi 4.

*It is recommended to download [git](https://git-scm.com/), for automatic updates of the server package.

## Texture Pack
The server has a special texture pack that makes the gameplay more interesting by changing the look of custom items. Server automatically downloads it at the time of joining the server. In case of any problems, make sure that this option is enabled at the time of entering the server address: 

![](https://imgur.com/68UjShN.png)

As if the above option is not helpful the pack can be downloaded manually [here](https\://www.dropbox.com/scl/fi/hmcwey1sxsi2e8yl1rhk3/SuperHardCoreSMP.zip?rlkey\=ij1zafkuzfkznfybnw4eucj18&dl\=1) (v0.2.2).

**The texture pack requires [Optifine](https://optifine.net/downloads) to work because of the use of [Cit](https://optifine.readthedocs.io/cit.html)!**

### **How to install texture pack?**
1. Download texture pack using upper link
2. Search in your pc **%appdata%**
3. Open folder called **.minecraft**
4. Donwloaded file drag to folder called **resourcepacks**