# Pool

```
/config/DemoTrade/Pool.json 
```
```1.16.5```

```yaml
restart: 1d
Legendary:
    amount: 2
    percentage: '2'
Mythical:
    amount: 3
    percentage: '2'
Ultra:
    amount: 5
    percentage: '5'
Shiny:
    amount: 2
    percentage: '3'
Normal:
    amount: 320
    percentage: '83'
```

```1.21.1```

```yaml
restart: 3d
-legendary:
    amount: 2
    percentage: '2'
-mythical:
    amount: 3
    percentage: '2'
-ultra:
    amount: 5
    percentage: '5'
-shiny:
    amount: 2
    percentage: '3'
-normal:
    amount: 100
    percentage: '83'
```

```
Reload the Pool using /demotrade reload
```

# Pool Data

```
List of Pokémon in the Pool
```

***


```1.16.5```

```yaml
last-generated: 0
pokemon: []
```


```1.21.1```

```yaml
last-generated: 0
pokemon: []
```

# Lang

```
Do not edit anything that contains a marker such as %s, %d, %s
```


```
/config/DemoTrade/Lang/language.json
```

```1.16.5```

```yaml
menu-title: DEMOTRADE
pool-page-title: POOL - Page %s/%s
button-randomize: Randomize Pokemon
button-pool: Pool
no-pokemon-selected: There is no Pokémon selected.
invalid-slot: 'Error: Original Pokémon slot not found'
no-species-found: No Pokémon species were found.
previous-page: §aPrevious Page
next-page: §aNext Page
no-previous-page: §cNo Previous Page
no-next-page: §cNo Next Page
cooldown-lore: '§cCoolDown: %s'
ready-to-use: §a¡Ready to use!
no-pokemon-in-pool: No Pokémon available in the Pool.
pool-empty: The pool is empty.
obtained-pokemon: §a¡You have obtained §b%s §a(%s)!
type: '§fType: §7'
lore-form: '§fForm: §7%s'
-happiness: '§fFriendship: §7'
ability: '§fAbility: §7'
level: '§fLevel: §7'
growth: '§fGrowth: §7'
pokeball: '§fPokeball: §7'
hidden-power: '§fHiddenpower: §7'
nature: §fNature §7
evs: '§3EVs: §7'
ivs: '§3IVs: §7'
base-stats: '§3Basestats: §a'
-moves: '§fMoves: §7'
no-moves: §cNo moves
empty-slot: §cEmpty Slot
unknown: §cUnknown
lore-original-trainer: '§fO. Trainer: §7%s'
lore-unknown-trainer: §cUnknown

```
```1.21.1```

```yaml
menu-title: DEMOTRADE
menu-title-pool: POOL
button-randomize: Randomize Pokemon
button-pool: Pool
no-pokemon-selected: There is no Pokémon selected.
invalid-slot: 'Error: Original Pokémon slot not found'
no-species-found: No Pokémon species were found.
previous-page: §aPrevious Page
next-page: §aNext Page
no-previous-page: §cNo Previous Page
no-next-page: §cNo Next Page
cooldown: 'Cooldown: %s'
ready-to-use: ¡Ready to use!
no-pokemon-available: No Pokémon available in the Pool.
pool-empty: The pool is empty.
party-could-not-load: The party could not be loaded.
obtained-pokemon: '[DemoTrade] ¡You have obtained %s (%s)!'
error-accessing-party: 'Error accessing the Party: %s'
type: '§fType: §7'
lore-form: '§fForm: §7%s'
-clones: '§cClones: §e'
-r-clones: '§cRemaining clones: §e'
-happiness: '§fFriendship: §7'
ability: '§fAbility: §7'
level: '§fLevel: §7'
growth: '§fGrowth: §7'
pokeball: '§fPokeball: §7'
hidden-power: '§fHiddenpower: §7'
nature: §fNature §7
evs: '§3EVs: §7'
ivs: '§3IVs: §7'
base-stats: '§3Basestats: §a'
-moves: '§fMoves: §7'
no-moves: §cNo moves
unknown: §cUnknown
lore-original-trainer: '§fO. Trainer: §7%s'
lore-unknown-trainer: §cUnknown
```

```
If the community wants to help translate into different languages ​​
I would appreciate it.
```

# Config

Config are automatically generated in **/config/DemoTrade/Config.json**

WWe can edit whether to use a Pool and how long players have to wait to change their Pokémon.


1.16.5

```yaml
enable-pool-button: true
cooldown: 24h
```
1.21.1

```yaml
enable-pool-button: true
cooldown: 24h
```
