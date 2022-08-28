# Launcher Settings

## Curseforge Guide

### Allocating more RAM
1. Click the settings cog in the bottom left corner of your Curseforge Launcher
2. Navigate to Minecraft under the Game Specific group.
3. Scroll down to Allocated Memory setting under the Java Settings group.
4. Allocate more ram through the slider noting that the recommended amount of RAM for MC Odyssey 2 is 8GBs while the minimum is 5-6GBs.
5. Relaunch the modpack.

### Custom JVM Arguments
1. Click the settings cog in the bottom left corner of your Curseforge Launcher
2. Navigate to Minecraft under the Game Specific group.
3. Scroll down to Additional Arguments setting under the Java Settings group.
4. Set the Arguments to your preferred argument, a preferred one is: `-XX:+UseG1GC -Dsun.rmi.dgc.server.gcInterval=2147483646 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M` as posted by CPW in [this Reddit Post](https://www.reddit.com/r/feedthebeast/comments/5jhuk9/modded_mc_and_memory_usage_a_history_with_a/?ref=share&ref_source=embed&utm_content=body&utm_medium=post_embed&utm_name=b3b9b39eb4e14a5cac26c36a4d1fe148&utm_source=embedly&utm_term=5jhuk9)
5. Relaunch the modpack.

### Fixing Modpack Installation
1. Right click on the modpack instance.
2. Click View Profile
3. Click on the three dots next to the Play button.
4. Click Repair Profile

### Updating Java Version
1. Click the settings cog in the bottom left corner of your Curseforge Launcher
2. Navigate to Minecraft under the Game Specific group.
3. Scroll down to Java Version setting under the Java Settings group.
4. Select the latest and highest number, (Preferably Java 1.8.0.301 or more, if it isn't available, please update your Java.)


## MultiMC Guide

### Installing MultiMC

Go to the website https://multimc.org , Click "Download & Install", Choose your operating system and download the program.
Extract the program to where you want it, such as your desktop, although somewhere close to the root of your drive would be better.
You have installed MultiMC!

### Adding the Modpack to MultiMC

Hit "Add Instance" -> Click "CurseForge" -> Search for "MC Odyssey" -> Click the pack -> Click "Ok" and wait for the pack to finish downloading.
You have now installed the Modpack!

### Allocating More RAM

Right-click your MC Odyssey Instance -> Click Edit Instance -> Click Settings -> Tick "Memory"
Change the field "Maximum Memory Allocation" to your desired RAM amount in megabytes (1024 x gigabytes)
Example: 8096MB

You will NOT need more than 8096MB to play MC Odyssey Lite. You will however want at least 10GB to play optimally, in the future allocating more is appreciated.

### Custom JVM Arguments

Right-click your MC Odyssey Instance - Click Edit Instance -> Click Settings -> Tick "Java arguments"
Add this to the text box below "Java arguments":

-XX:+UseG1GC -Dsun.rmi.dgc.server.gcInterval=2147483646 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M

These JVM arguments improve performance and Java's garbage collection. They are recommended by CPW in [this Reddit Post](https://www.reddit.com/r/feedthebeast/comments/5jhuk9/modded_mc_and_memory_usage_a_history_with_a/?ref=share&ref_source=embed&utm_content=body&utm_medium=post_embed&utm_name=b3b9b39eb4e14a5cac26c36a4d1fe148&utm_source=embedly&utm_term=5jhuk9)

### Fixing Modpack Installation

Sadly, MultiMC offers no built-in way of repairing your instances. You will have to completely reinstall the pack.
Right-click your MC Odyssey Instance -> Click "Delete" -> Click "Yes"
Re-install your instance through the "Add Instance" button.

You will have to repeat the "Allocating more RAM" and "Custom JVM Arguments" steps.

### Updating the Modpack

1. Sadly, MultiMC offers no built-in way of updating your instances. You will have to completely reinstall the pack.
2. Right click on the installation and hit Minecraft Folder.
3. Backup both your Journeymaps folder and options.txt files.
4. Right-click your MC Odyssey Instance -> Click "Delete" -> Click "Yes"
5. Re-install your instance through the "Add Instance" button.
6. Add both JourneyMaps folder and options.txt file to the new instance. (Also by right-clicking then clicking 'Minecraft Folder')

You will have to repeat the "Allocating more RAM" and "Custom JVM Arguments" steps.