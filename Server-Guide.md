# Creating your own server

## Bisecthosting Method

The easiest method to create a server is through the Bisecthosting support, as they offer full modpack installation. 
If you don't already own a server with them, use code Odyssey for 25% off. 

## Serverstarter Method

Open the config file, scroll down to where 'ForcedJavaPath' and using the instructions above it add your Java 17 path then simply run the server-starter bat file.

Once installed, you can move the files over to your host of choice or, if selfhosting, run the same file again. 

If you're unable to get a console/server gui to appear, head to the `setup` folder and open the `user_jvm_args` file, add the following args inside before launching the `run.bat`, changing the Minimum/Maximum ram as you see fit.
```
-Xms4G -Xmx6G
-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true -Dfml.readTimeout=180 -Dfml.queryResult=confirm --add-opens=java.base/sun.security.util=ALL-UNNAMED --add-opens=java.base/java.util.jar=ALL-UNNAMED -XX:+IgnoreUnrecognizedVMOptions 
```

## Manual Method

### Installation Process
1. Head to your Odyssey installation on the CurseForge launcher and check what Forge Version it's currently running before heading to the official forge server and downloading an installer for the same version 
https://files.minecraftforge.net/net/minecraftforge/forge/index_1.18.2.html

2. Create a folder anywhere, perhaps your desktop, and run the jar you just downloaded. 

3. Click Install Server then select the folder you just created, hit okay and wait.

4. After it's done, hit your start button and type in run.
5. Write in 'notepad' in the run window and hit enter. 
6. Paste the following into your notepad:
`java -Xmx6144M -Xms6144M -jar server.jar nogui`
`PAUSE`
Make sure to rename the server.jar to forge-version.jar (Example: forge-1.16.5-36.2.35.jar)
7. Click on file, save as and save it as launch.bat in the Server Folder we created. 
8. Launch the bat file. 

9. Once it's done,  Open the CurseForge launcher and head to the Odyssey installation, hit the three dots and click "Open Folder"

10. Copy the following files from the Client-side installation (The one you just opened!) to the Server folder (The one we created earlier!): 
[config, defaultconfigs, kubejs, mods] 

11. Delete the client-side mods (Listed below) from the server folder. 

12. Open the eula.txt and accept the minecraft EULA. 

13. Launch the server once more (But remember to set the server's properties, more on this below, don't skip it!) 

### Client-side Mods
`Ding, Extreme Sound Muffler, Better Biome Blend, Better Advancements, ClientTweaks, Configured, CTM, Controlling, CraftPresence, FPSReducer,  Extra Overlays, DrippyLoadingScreen,  Rubidium, Overloaded Armor Bar, OAuth, Rubidium Extras, Magnesium Extras, Textrues Rubidium, My Server Is Compatible, Entity Collision, Toast Control, TipTheScales, , Entity Culling, FancyMenu, Better Fps - Render Distance, DrawerFPS, MemorySettings, DynamicLights, Mod Name Tool Tip`

,
### Server.properties


You should set the server.properties as you see fit but some parts of them should be set to specific values, these parts being the following:
- `max-tick-time=60000` should be changed to `max-tick-time=-1`

The rest can be changed as you see fit (Details for them below from the Minecraft Fandom Wiki), just remember to only do it when the server's *completely* shut down to avoid any issues.
https://minecraft.fandom.com/wiki/Server.properties

# Updating your server

Updating the server is simple, but before you do it, head over to the latest update's changelog and check if "Forge Updated" is written in the additions section, if yes, skip over step 1. 

1. Repeat the forge installation steps (1-3) in the Server Creation guide. 
2. Update the run.bat with the new forge.jar name. 
3. In your server folder, delete the following folders [config, defaultconfigs, kubejs, mods worldshape] and replace them with the ones in your client.


# Maintaining your own server

To Maintain your own server's TPS, you'll need to do a few things occasionally, these include but are not limited to:

## Using Custom Arguments.
Most recommended Arguments are the ones created by Aikars. 
You should give them a look, personally, and decide whether or not you would like to use them as I can't officially endorse them having not tried them personally but I was told they greatly improve TPS. 
They are as follows:
`-Dterminal.jline=false -Dterminal.ansi=true -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:InitiatingHeapOccupancyPercent=15 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true`

## Using Spark/Obfuscate to determine issues.
Spark and Obfuscate both, in their own ways, determine the cause of trouble. 
Spark helps me (Through discord support) provide an opinion on what could be causing the lag you'd be facing, Obfuscate would give you a more personal look on what entities are causing the most ticking. 

###For spark, follow this little guide I wrote:

* Run /spark profiler --timeout 50 to see the normal processes in 50 seconds then after 5-10 minutes, run /spark profiler stop and save the link.
* Run /spark profiler --only-ticks-over 100 to see what is causing ticks that take more than 100 ms then after 5-10 minutes, run /spark profiler stop and save the link.


## Restarting the server automatically every 12 hours [IMPORTANT].
Best thing to do to your server is let it restart every 12 hours, this is easily done through Bisecthosting/Multi-craft's website, manually, you'll need to change the launch.bat.
