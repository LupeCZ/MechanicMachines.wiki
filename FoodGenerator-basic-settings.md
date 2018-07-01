# Config.yml
look into file config.yml.  
``` 
  foodgenerator:
    name: §0§l[§6§lFoodGenerator§0§l] 
    lore: §aThis_special_block|_§acan_drop_food|_§aand_drop_it_on_ground.
    cooldown: '5'
    max_food_drop: '3200'
    use: 'true'
    log:
      Break:
        all: 'true'
        player: 'true'
      Place:
        all: 'true'
        player: 'true'
    drops: 
      melon: 'true'
      fish: 'true'
      gapple: 'true'
      gapple:2: 'true'
      steak: 'true'
      porkchop: 'true'
      rabbit: 'true'
      carrot: 'true'
      potato: 'true'
      apple: 'true'
      cake: 'true'
      pumpkin_pie: 'true'
      chicken: 'true'
      bread: 'true'
      baked_potato: 'true'
      mushroom_stew: 'true'
      rabbit_stew: 'true'
``` 
`  name: §0§l[§6§lFoodGenerator§0§l]
`
This options define how will be called and show FoodGenerator, you can set your own name, for example: FeedMe :)  
`    lore:  §aThis_special_block|_§acan_drop_food|_§aand_drop_it_on_ground.`  
Here you can define lore of FoodGenerator. Lore will be shown when you will have FoodGenerator as material (in inventory). You can fully customize it. Symbol | makes new line.   
`    max_food_drop: '3200'`
This value defines how many food could FoodGenerator drop before it will be stopped it and need restart.
`use: 'true'`  
This value defines if FoodGenerator could be used  
No, look to log part.  
`all: 'true'`  
This define if MechanicMachines could logging destroing/placing FoodGenerator in file where are writen all players. This file is located in MechanicMachines/logs/FoodGenerator/<Break/Place>/all.txt  
`player: 'true'`   
This define if MechanicMachines could logging destroing/placing FoodGenerator in file where is writen event player. This file is located in MechanicMachines/logs/FoodGenerator/<Break/Place>/Players/[player].txt.  
Not, look to drops part.  
``` 
    drops: 
      melon: 'true'
      fish: 'true'
      gapple: 'true'
      gapple:2: 'true'
      steak: 'true'
      porkchop: 'true'
      rabbit: 'true'
      carrot: 'true'
      potato: 'true'
      apple: 'true'
      cake: 'true'
      pumpkin_pie: 'true'
      chicken: 'true'
      bread: 'true'
      baked_potato: 'true'
      mushroom_stew: 'true'
      rabbit_stew: 'true'
``` 
Here you can set which types of food can FoodGenerator generate and drop. Use 'false' to block.  
# Player
Setting by player is ultimatly easy. Player only place FoodGenerator and then click on it to on/off. It will start to generate. Player can make water pool to move all food into hopper and then into chest. 