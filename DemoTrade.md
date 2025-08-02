# Introduction

DemoTrade is a Forge-based sidemod designed to enhance the Pixelmon experience by introducing a dynamic Pokémon trading system. With this mod, players can randomize their Pokémon using an advanced pool system. This can be disabled to choose a random Pokémon or a random Pokémon from the pools. This includes rarities such as Legendary, Mythical, Ultra Beast, Shiny Pokémon, and regular Pokémon.

The mod also supports cooldowns, customizable configurations, and an attractive visual interface thanks to GooeyLibs2. Administrators have full control over the configuration via JSON files, allowing them to adjust party sizes, probabilities, cooldowns, and more. Players can use commands like /demotrade, /demotrade reload, or interact with in-game menus to trade and manage their teams.


# First Install
```
Where are you going

/mods/DemoTrade.jar
```

# Create a pool

```
If you're wondering how to create a pool, here's how.
```

Guide to creating a Pool:

```
/config/DemoTrade/Pool.json 
```

```json
{
  "restart": "1d", //Time in which it is restored
  "Legendary": {
    "amount": 2,   //Number of Pokémon of this rarity per page
    "percentage": "2"  //In total, the sum of all the percentages 
  },                   //has to give us 100 and this is the probability 
  "Mythical": {        //of getting this Pokémon.
    "amount": 3,
    "percentage": "2"
  },
  "Ultra": {
    "amount": 5,
    "percentage": "5"
  },
  "Shiny": {
    "amount": 2,
    "percentage": "3"
  },
  "Normal": {
    "amount": 320,
    "percentage": "83"
  }
}
```

[SAMPLE VIDEO](https://youtu.be/tXDKMQPgrXo)

```
Reload the Pool using /demotrade reload
```

```
Remember that to use these commands you need certain permissions.
```

# Commands and Permissions

<table><thead><tr><th width="393.5555419921875">command</th><th>permission</th><th data-hidden>Description</th></tr></thead><tbody><tr><td><code>/demotrade</code></td><td>minecraft.command.demotrade</td><td></td></tr><tr><td><code>/demotrade reload</code></td><td>minecraft.command.reload</td><td></td></tr><tr><td><code>/demotrade pool reload</code></td><td>minecraft.command.pool.reload</td><td></td></tr><tr><td><code>/demotrade pool restart</code></td><td>minecraft.command.pool.restart</td><td></td></tr></tbody></table>