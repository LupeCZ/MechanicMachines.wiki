# Config.yml
Now, look into file config.yml.  
``` 
   breaker:  
    name: §0§l[§6§lBreaker§0§l] 
    lore: §aThis_special_block|_§acan_mine_blocks_and_put_|_§ato_chest_below_it.
    max_blocks_break: '3200'  
    use: 'true' 
    log: 
      Break:  
        all: 'true'  
        player: 'true'  
      Place:  
        all: 'true'  
        player: 'true'
``` 
`  name: §0§l[§6§lBreaker§0§l]
`
This options define how will be called and show Breaker, you can set your own name, for example: MyLittleMiner :)  
`    lore: §aThis_special_block|_§acan_mine_blocks_and_put_|_§ato_chest_below_it.`  
Here you can define lore of Breaker. Lore will be shown when you will have breaker as material (in inventory). You can fully customize it. Symbol | makes new line.  
`  max_blocks_break: '3200'`  
This value define how many blocks will breaker destroy. Its usefull if you don't want to have lags and don't want that breaker will run when owner is offline.  
`use: 'true'`  
This value defines if breaker could be used  
No, look to log part.  
`all: 'true'`  
This define if MechanicMachines could logging destroing/placing breaker in file where are writen all players. This file is located in MechanicMachines/logs/breaker/<Break/Place>/all.txt  
`player: 'true'`  
This define if MechanicMachines could logging destroing/placing breaker in file where is writen event player. This file is located in MechanicMachines/logs/breaker/<Break/Place>/Players/[player].txt.  
# Player  
Setting by player is easy. Player only place Breaker, chest above it and then click on it to on/off. It will start to mine. Player can make hopper from chest to make large farm!