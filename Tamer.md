# Config.yml
look into file config.yml.  
``` 
  tamer:
    use: 'true'
    name: §0§l[§a§lTamer§0§l]
    lore: §aThis_special_block|_§acan_tame_entities_in_radius_
    maxtime: '20' #max tame time
    cooldown: '10'  #cooldown before tamed
    radius: '10' #radius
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
This value defines how many times could Tamer check around and find animals to tame before it will need restart.  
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
