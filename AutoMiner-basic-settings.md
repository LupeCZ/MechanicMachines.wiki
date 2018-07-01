# Config.yml
look into file config.yml.  
``` 
  autominer:
    name: §0§l[§a§lAutominer§0§l]
    lore: §aThis_special_block|_§acan_mine_blocks_around_it_and_put_|_§ato_chest_above_it.
    radius: '20' 
    use: 'true'
    log:
      Break:
        all: 'true'
        player: 'true'
      Place:
        all: 'true'
        player: 'true'
``` 
`  name: §0§l[§a§lAutominer§0§l]  
`
This options define how will be called and show AutoMiner, you can set your own name, for example: FindMeOres! :)  
`    lore:  §aThis_special_block|_§acan_mine_blocks_around_it_and_put_|_§ato_chest_above_it.`  
Here you can define lore of AutoMiner. Lore will be shown when you will have AutoMiner as material (in inventory). You can fully customize it. Symbol | makes new line.   
`    radius: '20''`  
This define radius of searching for ores  
`use: 'true'`  
This value defines if AutoMiner could be used  
No, look to log part.  
`all: 'true'`  
This define if MechanicMachines could logging destroing/placing AutoMiner in file where are writen all players. This file is located in MechanicMachines/logs/AutoMiner/<Break/Place>/all.txt  
`player: 'true'`   
This define if MechanicMachines could logging destroing/placing AutoMiner in file where is writen event player. This file is located in MechanicMachines/logs/AutoMiner/<Break/Place>/Players/[player].txt.

# Player
AutoMiner is not fully automatic. Player must place AutoMiner, ** SET SALVAGE ** and then click on AutoMiner. All ores in radius will go into SALVAGE.

# How to set salvage?
1. Place chest, hopper, dropper, furnace or trapped chest  
2. use command /autominer set salvage  
3. click on the placed block to set salvage  
COMPLETE!  
If do you want to set salvage to another location, use /AUTOMINER RESET SALVAGE!  
