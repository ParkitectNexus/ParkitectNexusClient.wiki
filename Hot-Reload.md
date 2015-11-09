- [Introduction](#introduction)
- [Requirements](#requirements)
- [How To](#how-to)

Introduction
------------
When you're developing a mod it isn't very handy to restart the whole game to load your new changes. That's why the ParkitectNexus Client makes it possible to reload your changes while you're playing, called Hot reload.

Requirements
------------
- IsDevelopment should be true in your [mod.json](configuring-mod.json)

How To
------
Start Parkitect through the mod launcher, this will start your mod as normal. When you've tested and made some changes to your mod, start the launcher while the game is playing in the background. When you click launch, the client will attach to the running game instead of creating a new instance. While attached, it triggers onDisable of your old version, compiles a new dll of your mod, injects the new version and triggers onEnable on your new version.

If you're using Visual Studio, you can make developing even easier. Right click on your project in the Solution Explorer > Properties > Debug. Under 'Start Action' select 'Start external program' and browse to your ParkitectNexus Client installation directory and select `ParkitectNexusClient.exe`. Under 'Start Options' set 'Command line arguments' to `--launch`. Now each time you start debugging your project (Debug > Start Debugging or press `F5`) the game will launch with mods, or if your game is already running the mod will be reloaded.