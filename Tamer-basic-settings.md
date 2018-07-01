# Config.yml
look into file config.yml.  
``` 
  tamer:
    use: 'true'
    name: §0§l[§a§lTamer§0§l]
    lore: §aThis_special_block|_§acan_tame_entities_in_radius_
    maxtime: '20' 
    cooldown: '10'  
    radius: '10' 
    log:
      Break:
        all: 'true'
        player: 'true'
      Place:
        all: 'true'
        player: 'true'
``` 
`  name: §0§l[§6§lTamer§0§l]
`
This options define how will be called and show Tamer, you can set your own name, for example: MakeMyPet :)  
`    lore:  §aThis_special_block|_§acan_tame_entities_in_radius_`  
Here you can define lore of Tamer. Lore will be shown when you will have Tamer as material (in inventory). You can fully customize it. Symbol | makes new line.   
`    maxtime: '20''`  
This value defines how many animals can Tamer tame in ONE activate.  
`    cooldown: '10'` 
This define cooldoown before checking (in seconds)  
`    radius: '10'`  
This define radius of searching FROM tamer  
`use: 'true'`    
This value defines if Tamer could be used  
No, look to log part.  
`all: 'true'`  
This define if MechanicMachines could logging destroing/placing Tamer in file where are writen all players. This file is located in MechanicMachines/logs/Tamer/<Break/Place>/all.txt  
`player: 'true'`   
This define if MechanicMachines could logging destroing/placing Tamer in file where is writen event player. This file is located in MechanicMachines/logs/Tamer/<Break/Place>/Players/[player].txt.  
# Player  
Player settings is not hard. Tamer is not automatic. Player need these things to tame: **FISH**, **BONE** and **APPLE**. Every stuff is for certain type of mob - **bone** is for taming **wolfs**, **fish** is for taming **ocelots** and **apple** is for taming of **horse.** Player must place Tamer on ground and then place chest above it and put stuffs for tame into this chest. Then click on Tamer to search animals to tame. 