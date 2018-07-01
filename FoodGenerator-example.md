This is configuration of FoodGenerator that generate 128 pieces of food before automatically turning off, is named "Feeder", generate every 60 seconds, dropping all except golden apples and cake and logging breaking and placing into file all.txt.  
```
  foodgenerator:
    name: §0§l[§8§lFeeder§0§l] #name of FoodGenerator
    lore: §aThis_special_block|_§acan_drop_food|_§aand_drop_it_on_ground.
    cooldown: '60'
    max_food_drop: '128'
    use: 'true'
    log:
      Break:
        all: 'true'
        player: 'false'
      Place:
        all: 'true'
        player: 'false'
    drops:  
      melon: 'true'
      fish: 'true'
      gapple: 'false'
      gapple:2: 'false'
      steak: 'true'
      porkchop: 'true'
      rabbit: 'true'
      carrot: 'true'
      potato: 'true'
      apple: 'true'
      cake: 'false'
      pumpkin_pie: 'true'
      chicken: 'true'
      bread: 'true'
      baked_potato: 'true'
      mushroom_stew: 'true'
      rabbit_stew: 'true'
```
This is configuration of FoodGenerator that generate 64 pieces of food before automatically turning off, is named "MeatFarm", generate every 60 seconds, dropping only all types of meat and logging breaking and placing into file all.txt.  
```
  foodgenerator:
    name: §0§l[§8§lMeatFarm§0§l] 
    lore: §aThis_special_block|_§acan_drop_food|_§aand_drop_it_on_ground.
    cooldown: '60'
    max_food_drop: '64'
    use: 'true'
    log:
      Break:
        all: 'true'
        player: 'false'
      Place:
        all: 'true'
        player: 'false'
    drops:  
      melon: 'false'
      fish: 'true'
      gapple: 'false'
      gapple:2: 'false'
      steak: 'true'
      porkchop: 'true'
      rabbit: 'true'
      carrot: 'false'
      potato: 'false'
      apple: 'false'
      cake: 'false'
      pumpkin_pie: 'false'
      chicken: 'true'
      bread: 'false'
      baked_potato: 'false'
      mushroom_stew: 'false'
      rabbit_stew: 'false'
```
This is configuration of FoodGenerator that generate 10 pieces of food before automatically turning off, is named "Vegetable", generate every 90 seconds, dropping only nature plants and logging breaking and placing into file of player.  
```
  foodgenerator:
    name: §0§l[§8§lVegetable§0§l] 
    lore: §aThis_special_block|_§acan_drop_food|_§aand_drop_it_on_ground.
    cooldown: '90'
    max_food_drop: '10'
    use: 'true'
    log:
      Break:
        all: 'false'
        player: 'true'
      Place:
        all: 'false'
        player: 'true'
    drops:  
      melon: 'true'
      fish: 'false'
      gapple: 'false'
      gapple:2: 'false'
      steak: 'false'
      porkchop: 'false'
      rabbit: 'false'
      carrot: 'true'
      potato: 'true'
      apple: 'true'
      cake: 'false'
      pumpkin_pie: 'false'
      chicken: 'false'
      bread: 'false'
      baked_potato: 'false'
      mushroom_stew: 'false'
      rabbit_stew: 'false'
```