<insert image>

**displays a small toast with information about the mob you just killed**  
![entity normal](https://i.ibb.co/1MXM1y4/entity-normal.png)

## Configuration

### How to find the configs?
- the config is located at `./minecraft/config/whatdidijustkill.json`
- the config is only available on the client, the server does not have a config
- you can use `/whatdidijustkill config show` to display a clickable link to the config file

### How to edit the configs?  
1. open the config file (any text editor should work)
2. edit the config file and save it once you are done
3. before you try to sync the config, check if the file has the correct json-syntax
    1. test your configuration for the syntax on this website: [https://jsonlint.com/](https://jsonlint.com/)
4. reload the config to make the changes effective
    1. while the game is running: `/whatdidijustkill config reload`
    2. while the game is stopped: the config will be loaded once you start the client

> [!CAUTION]
> If you try to sync a config with incorrect syntaxt, it will reset to the default values!

### How to reset the configs?
resetting a config means, changing all values to the default values
- if the client is closed, just delete the config you want to reset and it will be regenerated at the next start
- to reset a config while the client is running, execute following command `/whatdidijustkill config reset`

## Commands
a description for all commands and their syntax can be found [here](https://github.com/tristankechlo/WhatDidIJustKill/wiki/Commands)