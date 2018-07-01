# Config.yml
Now, look into file config.yml.  
``` 
  woodcutter:
    use: 'true'
    name: §b§lWood§c§lCutter
    lore: §aThis_special_block|§acan_cut_all_logs|in_some_radius_and|put_it_into_chest|above_it  
    radius:
      player: '10'
      block: '10'
    check:  
      cooldown: '10' 
    log:  
      Break:  
        all: 'true'  
        player: 'true'  
      Place:  
        all: 'true'  
``` 
`  name: §b§lWood§c§lCutter
`
This options define how will be called and show WodCutter, you can set your own name, for example: MySaw :)  
`    lore: §aThis_special_block|_§acan_mine_blocks_and_put_|_§ato_chest_below_it.`  
Here you can define lore of WodCutter. Lore will be shown when you will have WodCutter as material (in inventory). You can fully customize it. Symbol | makes new line.   
`use: 'true'`  
This value defines if WodCutter could be used  
Now, look to radius part.  
```     
    radius:
       player: '10'
``` 
WoodCutter work with players on server - it select them and then select all blocks in some radius around them. Here you can set radius FROM player TO WoodCutter
![](https://i.imgur.com/j5gChO0.png)
```     
    radius:
       block: '10' 
``` 
Here you can set radius FROM player TO tree
``` 
    check:
      cooldown: '10'
``` 
This value defines cooldoown between checks if there is any tree.
No, look to log part.  
`all: 'true'`  
This define if MechanicMachines could logging destroing/placing WodCutter in file where are writen all players. This file is located in MechanicMachines/logs/WodCutter/<Break/Place>/all.txt  
`player: 'true'`  
This define if MechanicMachines could logging destroing/placing WodCutter in file where is writen event player. This file is located in MechanicMachines/logs/WodCutter/<Break/Place>/Players/[player].txt.  
# Player  
Setting by player is ultimatly easy. Player only place WoodCutter and then click on it to on/off. It will start to mine. Player can make big farm by hoppers and chests :) 