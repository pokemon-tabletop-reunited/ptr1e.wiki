As of Beta version 1.1.3 DMs can now easily generate Pokémon from the Chat!

## Explanation
The Pokémon generation works through a formatted chat command. Where every 'command' you give **has** to be on a new line.
This allows you to generate any amount of Pokémon for your random encounter needs.

Pokémon generated in this way will also automatically:
- Get a random nature assigned
- Get (de-)evolved based on their level (multi-stages are randomly resolved)
- Get Random Abilities
- Get their latest 6 moves (prioritizing moves learned when evolving)
- Get a random gender
- Get distributed stats

## Example Usage
```
/ptug generate 1-10
pokemon bulbasaur
level 5-40
stats weighted
folder BulbasaurFolder
imgpath /uploads/ptu/gen4-art/
```
This command will generate 1 to 10 Pokémon of the Bulbasaur line, ranging between level 5 & 40. Turning into Ivysaur/Venusaur if they are the right level for evolution. Their stat distribution method has been set to 'weighted', and all generated actors will be put in the folder named 'BulbasaurFolder'.
Finally, they will be given an avatar & token if one is present in the given img path (more details below).

## All Commands & Properties
| Command | Possible Properties | Note  |
| ------------- |:-------------:| -----|
| generate | `[number]` or `[number]-[number]` | Can be used as single number or range, f.e.: `generate 1` or `generate 1-10` |
| pokemon | `[species name]` or `[national dex id]` | |
| random | `[rollable table name]` | See [How to use the `random` command](#how-to-use-the-random-command)<br><br> Will override `pokemon` command. |
| stats | `random` or `weighted` or `basestats` | `random` distributes all stats randomly.<br>`weighted` distributes stats randomly based on weighted values which are based on your base stats + nature<br>`basestats` distributes stats evenly based on your base stats + nature |
| statrng% | `[number]` | **Optional**: % of level up points that should be distributed randomly, regardless of stat distribution method.<br><br>Ex: 10% can be written as: `0.1` or `10` |
| folder | `[Name of Folder]` | **Optional** - Is case-sensitive |
| imgpath | `[path to img folder]` | **Optional** - See [How to use the `imgpath` command](#how-to-use-the-imgpath-command) |
| imgext | `.[extension]` | **Optional** - The extension of your image files, defaults to `.png` |

## How to use the `imgpath` command
If you'd like to automatically apply images to your generated Pokémon you can use the `imgpath` command.
The value of this command should be a path to a folder which contains the images you wish to use for avatars & tokens.

Example: `/world/my-ptu-campaign/images/pokemon-sprites/` **Note:** you must always start & end with a `/`.

The images in the folder should be following one of the following formats:
- `BULBASAUR.png`
- `bulbasaur.png`
- `001.png`

### Example 
Given the following command
```
/ptug generate 1
pokemon bulbasaur
level 5
imgpath /world/my-ptu-campaign/images/pokemon-sprites/
```
One of the following files should be present in your foundry installation:
- `%yourfoundryinstallfolder%/data/world/my-ptu-campaign/images/pokemon-sprites/BULBASAUR.png`
- `%yourfoundryinstallfolder%/data/world/my-ptu-campaign/images/pokemon-sprites/bulbasaur.png`
- `%yourfoundryinstallfolder%/data/world/my-ptu-campaign/images/pokemon-sprites/001.png`

if your wish to use a different type of img file then `.png` you can use the `imgext` command to change it to any valid img type.

## How to use the `random` command
Instead of only generating 1 type of Pokémon you can instead generate random species based on a Rollable Table in your foundry world.

### Usage
Create a new Rollable Table and call it anything **without spaces in the name**.

Add new results where the `Result Type` = `Text` and `Result Details` = the name of a Pokémon Species or it's National Dex ID.
Optionally you can also add a weight which will be taken into consideration.

The table can now be used to randomly generate pokemon with.

### Example
Given the following command
```
/ptug generate 5
random forest
level 5
```
With the following Rollable Table called `forest` with items:
| Result Type | Result Details | Weight |
| :-------------: |:-------------:| :-----:|
| Text | Pidgey | 30 |
| Text | Rattata | 30 |
| Text | Hoothoot | 20 |
| Text | Poliwag | 19 |
| Text | Eevee | 1 |

5 level 5 pokemon will be generated, where every one of these pokemon has a 30% chance to be either a Pidgey or a Rattata, 20% chance to be a Hoothoot, 19% to be a Poliwag or a 1% chance to be an Eevee.