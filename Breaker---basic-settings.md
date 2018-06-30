# What is Breaker?
Breaker is machine which can break blocks under it and put it into chest above it. Its usefull the most in SkyBlock servers as helper when player need to mine from cobble/oregenerator. This block can break absolutely every block and can be used for a lot things.

# Config.yml
Now, look into file config.yml.  
```  breaker:  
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
        player: 'true'`  
  name: §0§l[§6§lBreaker§0§l]
# What is Breaker?
Breaker is machine which can break blocks under it and put it into chest above it. Its usefull the most in SkyBlock servers as helper when player need to mine from cobble/oregenerator. This block can break absolutely every block and can be used for a lot things.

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
This define if MechanicMachines could logging destroing/placing breaker in file where all writen all players. This file is located in MechanicMachines/logs/breaker/Break/Place/all.txt  