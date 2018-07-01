Have you ever wanted to have Machines? Fine, you can have it with this Skript!

# Download
https://www.spigotmc.org/resources/mechanic-machines-•-configurable•-no-bugs-•-logging-•-new-machine.45714/
# Requirements
- SkUtilities
- WildSkript
- Skript
- Vault
- Compatible economy plugin
- SkQuery

# Opportunities
- Logging breaking/placing machines
- fully configuratible shop
- very easy to use and configure

# Installation
1. Download Skript and put it to root/plugins
2. Download SKUtilities and put it to root/plugins
3. Download WildSkript and put it to root/plugins
4. Download SkQuery and put it to root/plugins
5. Restart the server
6. Download MechanicMachines and put it to Skript/scripts file
7. Write /sk reload MechanicMachines
Complete

# How to update
First way - Manually
Manually update is to own risk!
This way is WITHOUT lose data (reset config.yml and locales to default)
1. Open files locale/en.yml, locale/cz.yml and config.yml
2. Look here, on spigot and check what you HAVEN´T GOT IN FILES
3. copy and paste these things to files
4. rewrite "version" in config.yml to latest version (to date 21.8 2017 is LATEST VERSION 1.2
5. download new Skript file from Spigot
6. delete old MechanicMachines.sk and upload new
7. Restart your server

# Second way - AUTOMATICALLY
This way is 100% safe, but it is with lose data! (reset config.yml and locales to default)
1. Delete folder Mechanic Machines
2. Delete file in Skript/scripts/MechanicMachines.sk
3. Download new version of MechanicMachines
4. put new version to Skript/scripts
5. Restart the server

# Machines
It contains 5 machines - FoodGenerator, Tamer, Breaker, WoodCutter and AutoMiner

## FoodGenerator 
Emerald block that can generate food - you can set what food Skript could generate and you can set cooldown between generate. Examples of farms

 
## Breaker 
This is special block that can break blocks over it and put it on chest above it. IT MUST HAVE CHEST ABOVE IT FOR FUNCTION! This block will break max blocks and then it will be turn off.

## Tamer
 This special block can tame mobs around. You need to have chest over tamer and in chest some things - Fish - if do you want to tame ocelot, bone - if do you want to tame wolf or apple - if do you want to tame horse.

## AutoMiner
this block mines ores around and put it to salvage - salvage can be set in furnace, trapped chest, hopper, dropper or chest.  Autominer mine ONLY ores.
# HOW TO SET SALVAGE
1. Place chest, hopper, dropper, furnace or trapped chest
2. use command /autominer set salvage
3. click on the placed block to set salvage
COMPLETE!
If do you want to set salvage to another location, use /AUTOMINER RESET SALVAGE

## WoodCutter  
This block check logs in some radius and then but them and put them into chest above it. It loop on intervals which can be set in config.yml.  
# Commands  
This skript haven´t got a lot of commands. The most things is configurable in config or locales files  
givebb <player> - give breaker to player  
`/givefg <player> - give foodgenerator to player  
/givewc <player> - give WoodCutter to player  
/mm reload config - reload config file  
/mm reload locales - reload locales file  
/giveautominer <player> - give autominer to player  
/givetm <player> - give tamer to player  
/mm version - get informations of versions  

# Permissions
*MechanicMachines.give.breaker - allow player to do /givebb  
*MechanicMachines.give.foodgenerator - allow player to do /givefg  
*MechanicMachines.give.woodcutter - allow player to do /givefg  
*MechanicMachines.reload - allow player to do /mm reload  
*MechanicMachines.give.tamer - allow player to do /givetm  
*MechanicMachines.give.autominer - allow player to do /giveautominer  
*MechanicMachines.set.salvage - allow player to do /autominer set salvage  
*MechanicMachines.reset.salvage - allow player to do /autominer reset salvage    
*MechanicMachines.see.version - allow player to do /mm version  

