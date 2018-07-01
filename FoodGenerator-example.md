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