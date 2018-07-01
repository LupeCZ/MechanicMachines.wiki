This is configuration of breaker that break 64 blocks before automatically turning off, is named "MYMiner" and logging breaking and placing into file all.txt.  
```
  breaker:
    name: §0§l[§6§lMyMiner§0§l]
    lore: §aThis_special_block|_§acan_mine_blocks_and_put_|_§ato_chest_below_it.
    max_blocks_break: '64'
    use: 'true'
    log:  
      Break:
        all: 'true'
        player: 'false'
      Place:
        all: 'true'
        player: 'false'
```

This is configuration of breaker that break 20 stacks of blocks before automatically turning off, is named "M" and logging breaking into file player.txt and breaking into file all.txt 
```
  breaker:
    name: §0§l[§6§lMyMiner§0§l]
    lore: §aThis_special_block|_§acan_mine_blocks_and_put_|_§ato_chest_below_it.
    max_blocks_break: '1280'
    use: 'true'
    log:  
      Break:
        all: 'false'
        player: 'true'
      Place:
        all: 'true'
        player: 'false'
```