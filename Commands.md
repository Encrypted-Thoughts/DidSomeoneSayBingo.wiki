### `/teamtp`

Arguments: none

Teleport to a random teammate that's more than 50 blocks away.

***

### `/clarify [row] [col]`

Arguments: 
- row: `integer` specify the row 1-5 on the bingo card.
- col: `integer` specify the column 1-5 on the bingo card.

Get the name of the item at the specified row and column on the bingo card.

***

### `/leave`

Arguments: none

Leave the game and your current team and be teleported back to the spawn hub.

***

### `/playercount`

Arguments: none

Get the total number of players online.

***

### `/bingo`

Arguments: none

Gets this list of commands and their descriptions.

***

### `/bingo generate [start?]`

Arguments: 
- start: `boolean` Optional argument to trigger starting the game after generating.

Generates a new bingo card and optionally starts a game at the same time.

***

### `/bingo start`

Arguments: none

Starts a game of bingo with the current generated card.

***

### `/bingo end` (Op Only)

Arguments: none

Command to forcefully end the current game of bingo.

***

### `/bingo preset [preset]`

Arguments: 
- preset: `string` Name of a predefined game preset. Corresponds to a config file.

Set the game settings to a predefined preset.

***

### `/bingo settings`

Arguments: none

View current bingo settings.

***

### `/bingo settings gamemode [mode]`

Arguments: 
- mode: `string` Specify the game mode from one of the three available options: bingo, lockout, blackout

Set the game mode type to play. Bingo: just normal bingo. Lockout: Getting an item locks it out from other teams. Win on bingo or getting the majority of items. Blackout: Get all the items to win.

***

### `/bingo settings dimension [dimension]` (Op Only)

Arguments: 
- dimension: `string` Specify the dimension to start the game in. This list corresponds to the BingoDimensions setting in the bingo.json config file.

Set the dimension the game will start in.

***

### `/bingo settings timer [minutes]`

Arguments: 
- minutes: `integer` Specify the time limit for the game. Setting to 0 means no time limit.

Set a time limit in minutes for the game. Set to 0 minutes for no timer.

***

### `/bingo settings radius [size]`

Arguments: 
- size: `string` Select an available size option: small, medium, or large

Set the size of the area that teams will be spawned in. This won't stop teams from spawning within 100 blocks of each other but reduces the chance they will with a larger area.

***

### `/bingo settings radius [size]`

Arguments: 
- size: `string` Select an available size option: small, medium, or large

Set the size of the area that teams will be spawned in. This won't stop teams from spawning within 100 blocks of each other but reduces the chance they will with a larger area.

***

### `/bingo settings randomize`

Arguments: none

Set game settings to a random game preset.

***

### `/bingo settings ySpawnOffset [offset]` (Op Only)

Arguments: 
- offset: `integer` Specify the height to offset from the spawn point.

The offset to spawn above the ground. Defaults to 50 for overworld and 0 for nether. So when spawning in the overworld the player would spawn 50 feet in the air above the ground and float down but in the nether players would spawn directly on the ground.

***

### `/bingo settings maxYLevel [y]` (Op Only)

Arguments: 
- y: `integer` Specify the highest point a spawn point will be found at.

The max height at which to find a spawn point. Defaults to 200 for overworld and 110 for nether.

***

### `/bingo settings effects add [effect] [duration] [ambient] [particles] [icon] [respawn]`

Arguments: 
- effect: `status effect` Specify a minecraft status effect to apply.
- duration: `integer` Specify the length in seconds the effect will apply for.
- amplifier: `integer` Specify the strength between 0-255 that the effect will have.
- ambient: `boolean` Particles are less visible if set to true.
- particles: `boolean` Sets whether particles are shown or not.
- icon: `boolean` Sets whether the status effect icon is shown or not.
- respawn: `boolean` Sets whether to give the effect on respawning or just at initial spawn.

Add a status effect to play the game with.

***

### `/bingo effects remove [effect]`

Arguments: 
- effect: `status effect` Specify a minecraft status effect to remove.

Remove a status effect from those that would apply when starting a game.

***

### `/bingo effects clear`

Arguments: none

Remove all status effects that would apply when starting a game.

***

### `/bingo settings equipment add [item] [amount] [respawn] [equip]`

Arguments: 
- item: `item` Set a minecraft item to give.
- amount: `integer` Set how many of the item to give.
- respawn: `boolean` Set whether to give the item on respawn or just on initial spawn.
- equip: `boolean` Set whether to auto equip the item. Mostly useful with automatically equiping armor on game start.

Add starting equipment to begin the game with. Enchantments can be added but currently this must be done as part of a preset config file.

***

### `/bingo settings equipment remove [item]`

Arguments: 
- item: `item` Set a minecraft item to remove.

Remove an item from the list of starting equipment to give at game start.

***

### `/bingo settings equipment clear`

Arguments: none

Remove all items from the list of starting equipment to give at game start.

***

### `/bingo settings equipment stone | iron | diamond | food`

Arguments: none

Presets to make changing tools and giving bread easier than manually changing the equipment an item at a time.

***

### `/bingo settings items add [itempool]`

Arguments: 
- itempool: `string` Specify an item pool to be added for picking items to go on the bingo card. Corresponds to predefined config files.

Add an item pool. New Item pools can be defined as config files.

***

### `/bingo settings items remove [itempool]`

Arguments: 
- itempool: `string` Specify an item pool to be removed from picking items to go on the bingo card.

Remove an item pool from the list used when generating a bingo card.

***

### `/bingo settings items clear`

Arguments: none

Remove all item pools from the list used when generating a bingo card.

***

### `/bingo getmap`

Arguments: none

Get a new a bingo card in case you toss yours away somehow during a game.

***

### `/bingo pvp [enabled]`

Arguments: 
- enabled: `boolean` Set whether pvp is enabled or disabled.

Enable or disable pvp for the server.

***

### `/bingo team join [team]`

Arguments: 
- team: `team` Specify one of the eight available team options: red, orange, yellow, green, pink, purple, cyan, or blue

Join one of the 8 available teams. Note that you must join using the bingo commands and not by setting your team using built in minecraft commands.

***

### `/bingo team set [player] [team]`

Arguments: 
- player: `player` Specify a player you want to set to be in a team.
- team: `team` Specify one of the eight available team options: red, orange, yellow, green, pink, purple, cyan, or blue

Set a player to a team.

***

### `/bingo team randomize [teams?]`

Arguments: 
- teams: `integer` Optional parameter to specify a specific number of teams to randomize players into.

Randomize all current bingo players equally to different teams if possible. Optionally can specify an amount of teams to randomize players into. Note that this only affects players that have already joined a team otherwise they will be ignored.

***

### `/bingo voteend`

Arguments: none

Start a vote to end the current game.

***

### `/bingo spawn spawnPoint [coords]` (Op Only)

Arguments: 
- coords: `coordinates` Set the x y z coordinates where the spawn point in the bingo hub should be.

Set the spawn point for the bingo spawn hub.

***

### `/bingo spawn displayPoint [coords]` (Op Only)

Arguments: 
- coords: `coordinates` Set the x y z coordinates where the bottom left block of the bingo display board should go.

Set the bottom left corner where the bingo board will generate.

***

### `/bingo spawn concrete [coords]` (Op Only)

Arguments: 
- coords: `coordinates` Specify an x y z coordinate to be changed into corresponding concrete colors for the game victor.

Set coordinates to change into the winning team colors in concrete on game end.

***

### `/bingo spawn concrete start | end [coords]` (Op Only)

Arguments: 
- coords: `coordinates` Specify an x y z coordinate to be changed into corresponding concrete colors for the game victor.

Set coordinates for an area that should be changed into the winning team colors in concrete on game end by setting a start point and then an end point so that the entire cuboid area will be selected.

***

### `/bingo spawn glass [coords]` (Op Only)

Arguments: 
- coords: `coordinates` Specify an x y z coordinate to be changed into corresponding glass colors for the game victor.

Set coordinates to change into the winning team colors in glass on game end.

***

### `/bingo spawn glass start | end [coords]` (Op Only)

Arguments: 
- coords: `coordinates` Specify an x y z coordinate to be changed into corresponding glass colors for the game victor.

Set coordinates for an area that should be changed into the winning team colors in glass on game end by setting a start point and then an end point so that the entire cuboid area will be selected.

***