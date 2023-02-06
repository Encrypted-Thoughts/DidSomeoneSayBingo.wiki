![bingo banner](https://user-images.githubusercontent.com/50642352/213353537-06016837-9d01-44f5-a09d-b0c83d6781cf.png)
---

DSSBingo is a fabric version of my interpretation of minecraft bingo intended to be able to run as a server side only mod where vanilla clients can join and play.

## Installation
The mod was mostly made with server side play in mind but it is possible to play single player. This likely currently won't play well with other minecraft worlds or instances so you'd need to set up a minecraft instance just for a bingo modpack.

See the server side installation instructions at the [server installation instructions page](https://github.com/Encrypted-Thoughts/DidSomeoneSayBingo/wiki/Installation#server) or the single player installation instructions at the [single player installation instructions page](https://github.com/Encrypted-Thoughts/DidSomeoneSayBingo/wiki/Installation#single-player).

## Game Info
Minecraft Bingo, as this mod does it, is a minigame where players team up in up to 8 teams to find items on a randomly generated 5x5 bingo card. The first team to get bingo or the team with the most items found at the end of the time limit wins the game.

### Game Modes
Currently there are three different game varieties supported.
| Mode | Description |
| :--- | :--- |
| Bingo | The first team to complete a row, column, or diagonal on the bingo card wins the game. |
| Lockout | The same as Bingo except with the added twist that only a single team can claim each item and then it locks out so other teams can no longer get it. The game will also complete early if a team obtains a substantial lead in items. |
| Blackout | The first team to find all items on the bingo card wins the game. |
| Hidden | The same as Bingo except the diagonal items start out hidden and are revealed every two minutes during the game. |

### Game Presets
Game presets are essentially just a way to save game settings so that they can be quickly changed with a single command. There are few presets that are created by default by DSSBingo but more can be [created by adding config files to represent whatever preset you want](https://github.com/Encrypted-Thoughts/DidSomeoneSayBingo/wiki/Configs#game-presets).

| Preset | Description |
| :--- | :--- |
| Overworld - Easy | Spawn in the overworld with stone tools and find items currated to be on the easier side to find. |
| Overworld - Normal | Spawn in the overworld with stone tools and find items currated to be moderately difficult to find. |
| Overworld - Hard | Spawn in the overworld with stone tools and find items currated to be on the more difficult side to find. |
| Overworld - Super | Spawn in the overworld with netherite tools, armor, and helpful status effects and find normal difficulty items. Meant to be a more fast paced game that removes some of the more tedious repetitive things you have to do as part of a normal game. |
| Overworld - Cursed | Spawn in the overworld with iron tools and not so helpful status effects... Mostly blindness and super speed. See how many items you can get. |
| Nether | Spawn in the nether with diamond tools and find items currated to be found in the nether. |

### Item Pools
Item pools are predefined lists of groups of items. A few come by default but like game presets it is possible to [define your own item pools as new config files](https://github.com/Encrypted-Thoughts/DidSomeoneSayBingo/wiki/Configs#item-pools).
| Item Pool | Description |
| :--- | :--- |
| Overworld - Easy | Items currated to be easy to find in the overworld |
| Overworld - Normal | Items currated to be moderately difficult to find in the overworld |
| Overworld - Hard | Items currated to be fairly difficult to find in the overworld |
| Nether | Items currated that can be found in the nether |
| All | Just a straight pool of every item in the game, excluding items only obtainable in creative. |

For more information about the specific items that can be found in each item pool see the item pool config page linked above.