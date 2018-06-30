Have you ever wanted to have Machines? Fine, you can have it with this Skript!

Requirements
[SPOILER="Requirements"]- SkUtilities
- WildSkript
- Skript
- Vault
- Compatible economy plugin
- SkQuery[/SPOILER]

Opportunities
- Logging breaking/placing machines
- fully configuratible shop
- very easy to use and configure

Installation
[SPOILER="Installation"]1, Download Skript and put it to root/plugins
2, Download SKUtilities and put it to root/plugins
3, Download WildSkript and put it to root/plugins
4, Download SkQuery and put it to root/plugins
5, Restart the server
6, Download MechanicMachines and put it to Skript/scripts file
7, Write /sk reload MechanicMachines
Complete![/SPOILER]

How to update
[SPOILER="Upgrade"]First way - Manually
Manually update is to own risk!
This way is WITHOUT lose data (reset config.yml and locales to default)
1, Open files locale/en.yml, locale/cz.yml and config.yml
2, Look here, on spigot and check what you HAVEN´T GOT IN FILES
3, copy and paste these things to files
4, rewrite "version" in config.yml to latest version (to date 21.8 2017 is LATEST VERSION 1.2
5, download new Skript file from Spigot
6, delete old MechanicMachines.sk and upload new
7, Restart your server

Second way - AUTOMATICALLY
This way is 100% safe, but it is with lose data! (reset config.yml and locales to default)
1, Delete folder Mechanic Machines
2, Delete file in Skript/scripts/MechanicMachines.sk
3, Download new version of MechanicMachines
4, put new version to Skript/scripts
5, Restart the server[/SPOILER]

Machines
It contains 5 machines - FoodGenerator, Tamer, Breaker, WoodCutter and AutoMiner

FoodGenerator - Emerald block that can generate food - you can set what food Skript could generate and you can set cooldown between generate. Examples of farms

 
Breaker - This is special block that can break blocks over it and put it on chest above it. IT MUST HAVE CHEST ABOVE IT FOR FUNCTION! This block will break max blocks and then it will be turn off.

Tamer - This special block can tame mobs around. You need to have chest over tamer and in chest some things - Fish - if do you want to tame ocelot, bone - if do you want to tame wolf or apple - if do you want to tame horse.

AutoMiner - this block mines ores around and put it to salvage - salvage can be set in furnace, trapped chest, hopper, dropper or chest.  Autominer mine ONLY ores.
[SPOILER="HOW TO SET SALVAGE"]HOW TO SET SALVAGE
1, Place chest, hopper, dropper, furnace or trapped chest
2, use command /autominer set salvage
3, click on the placed block to set salvage
COMPLETE!
If do you want to set salvage to another location, use /AUTOMINER RESET SALVAGE![/SPOILER]

WoodCutter
This block check logs in some radius and then but them and put them into chest above it. It loop on intervals which can be set in config.yml.
Config.yml
[CODE]
options:
  Skript:
    prefix: §0§l[§6§lMechanic Machines§0§l] #Prefix of Skript
    checkupdates: 'true' #if Skript could find updates
    version: '1.3' #DO NOT TOUCH THIS
    locale: en #locale - cs/en
  breaker:
    name: §0§l[§6§lBreaker§0§l] #name of breaker
    lore: §aThis_special_block|_§acan_mine_blocks_and_put_|_§ato_chest_below_it. #lore of breaker
    max_blocks_break: '3200' #Max blocks that breaker will break before need restart
    use: 'true' #if Breaker could be used
    log:  #setup logging
      Break:
        all: 'true'
        player: 'true'
      Place:
        all: 'true'
        player: 'true'
  foodgenerator:
    name: §0§l[§6§lFoodGenerator§0§l] #name of FoodGenerator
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
    drops:  #what drops could FoodGenerator drops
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
  autominer:
    name: §0§l[§a§lAutominer§0§l]
    lore: §aThis_special_block|_§acan_mine_blocks_around_it_and_put_|_§ato_chest_below_it.
    radius: '20' #radius of AutoMiner
    use: 'true'
    log:
      Break:
        all: 'true'
        player: 'true'
      Place:
        all: 'true'
        player: 'true'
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
  woodcutter:
    use: 'true'
    name: §b§lWood§c§lCutter
    lore: §aThis_special_block|§acan_cut_all_logs|in_some_radius_and|put_it_into_chest|above_it
    radius:
      player: '10' #radius from player and block
      block: '10' #radius wood
    check:
      cooldown: '10' #cooldown between checks
    log:
      Break:
        all: 'true'
        player: 'true'
      Place:
        all: 'true'
        player: 'true'

[/CODE]

locale - en.yml
[CODE]
message_breaker_break: <prefix> <breakername> §b§lwas succesfully destroyed and gived to you
message_breaker_placed: <prefix> <breakername> §b§lwas succesfully placed and you must on it
message_breaker_gived: <prefix> §b§lYou earned <breakername>
message_breaker_on: <prefix> <breakername> §b§lwas turn on succesfully
message_breaker_off: <prefix> <breakername>§b§l was turn off succesfully
message_breaker_give_not_permission: '<prefix> §c§lYou do not have permission to do
  it! Contact administrator if you think it is error! '
message_woodcutter_break: <prefix> <woodcuttername> §b§lwas succesfully destroyed and gived to you
message_woodcutter_placed: <prefix> <woodcuttername> §b§lwas succesfully placed and you must on it
message_woodcutter_gived: <prefix> §b§lYou earned <woodcuttername>
message_woodcutter_on: <prefix> <woodcuttername> §b§lwas turn on succesfully
message_woodcutter_off: <prefix> <woodcuttername>§b§l was turn off succesfully
message_woodcutter_give_not_permission: '<prefix> §c§lYou do not have permission to
  do it! Contact administrator if you think it is error! '
message_foodgenerator_break: <prefix> §b§l<foodgeneratorname> §b§lwas succesfully destroyed and gived to you
message_foodgenerator_placed: <prefix> <foodgeneratorname> §b§lwas succesfully placed and you must turn on it
message_foodgenerator_gived: <prefix> §b§lYou earned <foodgeneratorname>
message_foodgenerator_on: <prefix> <foodgeneratorname> §b§lwas turn on succesfully
message_foodgenerator_off: <prefix> <foodgeneratorname> §b§lwas turn off succesfully
message_foodgenerator_give_not_permission: '<prefix> §c§lYou do not have permission
  to do it! Contact administrator if you think it is error! '
message_autominer_break: <prefix> §b§l<autominername> §b§lwas succesfully destroyed and gived to you
message_autominer_placed: <prefix> <autominername> §b§lwas succesfully placed and you must turn on it
message_autominer_gived: <prefix> §b§lYou earned <autominername>
message_autominer_activated: <prefix> §b§l<autominername> §b§lwas activated and broke blocks
message_autominer_salvage_not_set: <prefix> §aSalvage is not set!
message_autominer_reset_salvage_no_perms: <prefix> §cYou cant do this_ if you think that its error, contact admin
message_autominer_set_salvage_no_perms: <prefix> §cYou cant do this_ if you think that its error, contact admin
message_autominer_salvage_reseted: <prefix> §aSalvage was reseted
message_autominer_set_salvage: <prefix> §aNow click on salvage
message_autominer_salvage_was_set: <prefix> §aSalvage was succesfully set
message_autominer_salvage_already_set: <prefix> §aSalvage is already set!
message_autominer_give_not_permission: '<prefix> §c§lYou do not have permission to
  do it! Contact administrator if you think it is error! '
message_crystal_give_not_permission: '<prefix> §c§lYou do not have permission to do
  it! Contact administrator if you think it is error! '
message_tamer_break: <prefix> §b§l<tamername> §b§lwas succesfully destroyed and gived to you
message_tamer_placed: <prefix> <tamername> §b§lwas succesfully placed and you must turn on it
message_tamer_on: <prefix> <tamername> §b§lwas turn on succesfully
message_tamer_off: <prefix> <tamername> §b§lwas turn off succesfully
message_tamer_gived: <prefix> §b§lYou earned <tamername>
message_tamer_give_not_permission: '<prefix> §c§lYou dont have permission to do this '
message_crystal_gived: <prefix> §b§lYou earned <crystalname>
plugin_update_available: <prefix> §4§lNew version is available! The newest version is <latestversion> and you are running on <version>. Download it from spigot!
plugin_update_not_available: '<prefix> §a§lYou are running on latest version (<version>). '
plugin_loaded_succesfully_broadcast: '<prefix> §a§l Script was loaded succesfully! '
plugin_loaded_succesfully_console: '<prefix> §a§lScript was loaded succesfully! '
plugin_reload_lang: '<prefix> §a§l Languages were succesfully reloaded '
plugin_reload_config: '<prefix> §a§l Config was succesfully reloaded '
plugin_error_reload: <prefix> §a§l Error! Use /mm reload <config/locales>
plugin_your_version: <prefix> §aYour version
plugin_latest_version: <prefix> §6Latest version
message_nomoney: <prefix> §c§lYou havent got enough money
message_itembought: <prefix> §c§lYou have bought item

[/CODE]

locale - cz.yml
[CODE]
plugin_error_reload: <prefix> §a§l Chyba! Pouzij /mm reload <config/locales>
message_breaker_break: <prefix> §b§l<breakername> §b§lbyl uspesne znicen a dan do invu
message_breaker_placed: <prefix> §b§l<breakername> §b§lbyl uspesne polozen a musis ho zapnout
message_breaker_gived: <prefix> §b§lZiskal jsi <breakername>
message_breaker_on: <prefix> §b§l<breakername> §b§lbyl uspesne zapnut
message_breaker_off: <prefix> §b§l<breakername> §b§lbyl uspesne vypnut
message_breaker_give_not_permission: '<prefix> §c§lNemas prava toto udelat. Pokud
  si myslis, ze se jedna o chybu, kontaktuj administratora! '
message_woodcutter_break: <prefix> §b§l<woodcuttername> §b§lbyl uspesne znicen a dan do invu
message_woodcutter_placed: <prefix> §b§l<woodcuttername> §b§lbyl uspesne polozen a musis ho zapnout
message_woodcutter_gived: <prefix> §b§lZiskal jsi <woodcuttername>
message_woodcutter_on: <prefix> §b§l<woodcuttername> §b§lbyl uspesne zapnut
message_woodcutter_off: <prefix> §b§l<woodcuttername> §b§lbyl uspesne vypnut
message_woodcutter_give_not_permission: '<prefix> §c§lNemas prava toto udelat. Pokud
  si myslis, ze se jedna o chybu, kontaktuj administratora! '
message_foodgenerator_break: <prefix> §b§l<foodgeneratorname> §b§lbyl uspesne znicen a dan do invu
message_foodgenerator_placed: <prefix> §b§l<foodgeneratorname> §b§lbyl uspesne polozen a musis ho zapnout
message_foodgenerator_gived: <prefix> §b§lZiskal jsi <foodgeneratorname>
message_foodgenerator_on: <prefix> §b§l<foodgeneratorname> §b§lbyl zapnut
message_foodgenerator_off: <prefix> §b§l<foodgeneratorname> §b§lbyl vypnut
message_foodgenerator_give_not_permission: '<prefix> §c§lNemas prava toto udelat.
  Pokud si myslis, ze se jedna o chybu, kontaktuj administratora! '
message_crystal_give_not_permission: '<prefix> §c§lNemas prava toto udelat. Pokud
  si myslis, ze se jedna o chybu, kontaktuj administratora! '
message_autominer_break: <prefix> §b§l<autominername> §b§lbyl uspesne znicen a dan do invu
message_autominer_placed: <prefix> §b§l<autominername> §b§lbyl uspesne polozen a musis ho zapnout
message_autominer_gived: <prefix> §b§lZiskal jsi <autominername>
message_autominer_activated: <prefix> §b§l<autominername> §b§lbyl aktivovan a vykopal bloky
message_autominer_give_not_permission: '<prefix> §c§lNemas prava toto udelat. Pokud
  si myslis, ze se jedna o chybu, kontaktuj administratora! '
message_autominer_salvage_not_set: <prefix> §aSberne misto neni nastaveno!!
message_autominer_reset_salvage_no_perms: <prefix> §cToto nemas pravo udelat
message_autominer_set_salvage_no_perms: <prefix> §cToto nemas pravo udelat
message_autominer_salvage_reseted: <prefix> §aSberne misto bylo resetovano
message_autominer_set_salvage: <prefix> §aNyni klikni tam, kam chces nastavit sberne misto
message_autominer_salvage_already_set: <prefix> §aSberne misto je jiz nastaveno!
message_autominer_salvage_was_set: <prefix> §aSberne misto bylo uspesne nastaveno
message_tamer_break: <prefix> §b§l<tamername> §b§lbyl uspesne znicen a dan do invu
message_tamer_placed: <prefix> §b§l<tamername> §b§lbyl uspesne polozen a musis ho zapnout
message_tamer_gived: <prefix> §b§lZiskal jsi <tamername>
message_tamer_on: <prefix> §b§l<tamername> §b§lbyl zapnut
message_tamer_off: <prefix> §b§l<tamername> §b§lbyl vypnut
message_tamer_give_not_permission: '<prefix> §c§lNemas prava toto udelat. Pokud si
  myslis, ze se jedna o chybu, kontaktuj administratora! '
message_crystal_gived: <prefix> §b§lZiskal jsi <crystalname>
plugin_update_available: <prefix> §4§lNova verze je dostupna - <latestversion>. Pouzivas verzi <version>. Stahni novou ze spigotu
plugin_update_not_available: '<prefix> §a§lBezis na nejnovejsi verzi (<version>). '
plugin_loaded_succesfully_broadcast: '<prefix> §a§l Skript byl uspesne zapnut! '
plugin_loaded_succesfully_console: '<prefix> §a§lSkript byl uspesne zapnut! '
plugin_reload_lang: '<prefix> §a§l Jazyky byly uspesne reloadnuty '
plugin_reload_config: '<prefix> §a§l Config byl uspesne znovunacten '
plugin_your_version: <prefix> §aTva verze
plugin_latest_version: <prefix> §6Posledni verze
message_nomoney: <prefix> §c§lNemas dostatek penez
message_itembought: <prefix> §c§lNakup byl uspesny

[/CODE]

Commands
This skript haven´t got a lot of commands. The most things is configurable in config or locales files.
/givebb <player> - give breaker to player
/givefg <player> - give foodgenerator to player
/givewc <player> - give WoodCutter to player
/mm reload config - reload config file
/mm reload locales - reload locales file
/giveautominer <player> - give autominer to player
/givetm <player> - give tamer to player
/mm version - get informations of versions

Permissions
MechanicMachines.give.breaker - allow player to do /givebb
MechanicMachines.give.foodgenerator - allow player to do /givefg
MechanicMachines.give.woodcutter - allow player to do /givefg
MechanicMachines.reload - allow player to do /mm reload
MechanicMachines.give.tamer - allow player to do /givetm
MechanicMachines.give.autominer - allow player to do /giveautominer
MechanicMachines.set.salvage - allow player to do /autominer set salvage
MechanicMachines.reset.salvage - allow player to do /autominer reset salvage
MechanicMachines.see.version - allow player to do /mm version

