## List of Field Magic

ID|Name|Damage | Price|Effect|Duration
--- |--- |--- |--- |--- |--- | 
01 | Thunder  | 10 | 800 | Lightning damage to all enemies on a target space | 
02 | Thunder+ | 40 | 2600 | Lightning damage to all enemies on a target space | 
03 | Blaze    | 30 | 1600 | Fire damage to all enemies on a target space | 
04 | Blaze+   | 50 | 3800 | Fire damage to all enemies on a target space | 
05 | Blizzard | 9999 |  | Ice damage to everyone on a target space | 
06 | Fireball | 60 |  | Damage to all enemies on the map | 
07 | Dragon   | 70 |  | Damage to all enemies on the screen | 
08 | AT down  |  | 300 | -25% AT to a target enemy | 7
09 | DF down  |  | 280 | -25% DF to a target enemy | 7
0A | SP down  |  | 100 | -25% SP to a target enemy | 7
0B | All down |  |  | -50% AT , DF and SP to a target enemy | 7
0C | Freeze   |  | 1000 | The target enemy is frozen | 5
0D | Poison   |  | 200 | The target enemy is poisoned | ∞
0E | Curse    |  | 3000 | The target enemy is cursed | ∞
0F | Fear     |  | 150 | The target enemy is feared | 7
10 | Weaken   |  | 1200 | The target enemy is weak | 7
11 | Sleep    |  |  | The target enemy is sleepy | 3
12 | Curse+   |  | 6000 | Curses all enemies on the screen | 
13 | Poison+  |  | 2800 | Poisons all enemies on the screen | 
14 | Doom     |  |  | The target is doomed | ?
15 | Tornado  |  | 1500 | Teleports the target enemy to a random town | 
16 | Convoke  |  | 5800 | Teleports all the enemies on this map to your space | 
17 | Puppet   |  |  | You take control of the target enemy | 1
18 | Conjure  |  | 12000 | Spawns a monster on the target town | 
19 | Silence  |  | 400 | The target player cannot use magic | 7
1A | Mix-up   |  | 40000 | Random effect among those:<br/>- Gives +2 to all stats<br/>- Spawns traps all over the continent<br/>- Swaps everyone's gear randomly<br/>- Swaps everyone's items and magic randomly<br/>- Swaps everyone's gold randomly | 
1B | Typhoon  |  | 3500 | All players on screen are teleported to the same random town |
1C | Summon   |  | 2400 | Spawns a monster on the target player |
1D | Swap     |  | 3200 | You swap places with the target player |
1E | Silence+ |  | 3600 | Silences all players on the map | 7
1F | Invasion |  |  | Spawns monsters in all the towns of the continent |
20 | Kinesis |  | 8000 | Teleports the target player or boulder to the target space |


## Magic Range

Some field magic targets every player on the screen.

Because the screen center is slightly off-center, it's possible for a player to be on the screen of another while not seeing them: 

[[/images/magic-range-01.png|magic-range-01]] [[/images/magic-range-02.png|magic-range-02]]

## List of Magic Attacks

ID | Name | Damage<br/>Multiplier | Effect
--- | --- | --- | ---
01 | Fire     | 20 | Damage
02 | Blaze | 50 | Damage
03 | Shock | 40 | Damage
04 | Frost | 70 | Damage
05 | Clone    |  | Damage (calculated like a strike attack)
06 | Teleport |  | Damage (calculated like a normal attack)
07 | Aurora   | 90 | Damage
08 | Curse    | 0 | Curses the enemy
09 | Sleep    | 0 | Puts enemy to sleep
0A | Banish   |  | 9999 damage to enemy. Sets your HP to one digit
0B | Drain    |  | Drains half of the enemy HP
0C | Swap     |  | Swap current HP
0D | Steal    |  | Steals gold. Deals no damage
0E | Rust     |  | Destroys equipment. Deals no damage.
0F | Inferno | 100 | Damage
10 | Poison   | 3 | Deals damage and poisons the enemy
11 | Steal    |  | Steals half gold, 1 item or 1 field magic. Deals no damage
12 | Rust |  | Destroys equipment.
13 | Charm    |  | Disables Attack & Strike. Deals no damage
14 | War Cry  |  | Enemy is feared. May deal damage.
15 | Massacre |  | Reduces the HP of all enemies in the fight to 1 digit
16 | Slash    |  | May kill instantly (without triggering any revival).
17 | Petrify  | 13 | Deals damage and turns enemy into stone
18 | Morph    |  | The caster turns into a carbon copy of their opponent
19 | Berserk |  | Deals damage with +50% AT
1A | Fireblow | 30 | Damage
1B | Soak     | 35 | Damage
1C | Squeeze  | 25 | Deals damage, immobilizes (player cannot act in combat and takes damage every turn equals to their level)
1D | Bind     |  | Deals damage and disables Counter & Escape
1E | Sap      |  | Reduces the magic uses by 1.
1F | Enflame  | 50 | Damage
20 | Tornado  | 50 | Deals damage. May destroy armor.
21 | Tsunami  | 50 | Damage
22 | Execute  |  | Deals 9999 damage
23 | Atomize  |  | May destroys all items or all magic of the opponent
24 | Hellfire | 66 | Damage
25 | Twister  |  |
26 | Thunder  | 65 | Deals damage and may destroy equipment.
27 | Rob      |  | Steals items
28 | Quake    | 50 | Deals damage and makes you skip next combat phase.
29 | Sing | 35 | Deals damage and confuse the enemy (the buttons/actions are mixed up)


## List of Magic Defenses

All magic defenses have the effect of negating a magic attack.

ID | Name | Additional Effect
--- | --- | ---
01 | Repel |
02 | Seize | Gives 1 magic use
03 | Seize+ | Gives 3 magic uses
04 | Seize++ | Gives 5 magic uses
05 | Heal | Heals 100 HP
06 | Heal+ | Heals 200 HP
07 | Heal++ | Heals 200 HP and gives 3 magic uses
08 | Seal | Disables the enemy magic attack
09 | Seal+ | Disables the enemy magic attack and magic defense
0A | Chain | Disables the enemy Counter and Escape
0B | Bounce | Reflects some damage back at the enemy
0C | M-Focus | Doubles your current Magic until end of fight
0D | D-Focus | Doubles your current Defense until end of fight
0E | Charm | Disables the enemy Attack and Strike
0F | Mirror | Returns the magic attack to the enemy
10 | Bounce+ | Reflects a lot of damage back at the enemy



## List of Magic Shops

Note: no magic shops in South America.

Here is a list of the magic available in shops with their full price.

Some locations may have 2 magic shops with different content.

EUR=Europe NA=North America AFR=Africa AUS=Australia<br/>
CC=Casino Cave
LC=Lava Cave
RT=Rabble Tower
FM=Freaky Mountain
UP=Underground Passage

Type|Name|ASIA|EUR|NA|AFR|AUS|CC|LC|RT|FM|UP
--- |--- |--- |--- |--- |--- |--- |--- |--- |--- |--- |--- | 
Field M.|SP down|100| || || || ||
Field M.|Fear|150| || || || ||
Field M.|Poison|200|200| |200| || || |
Field M.|DF down|280| || || || ||
Field M.|AT down|300|300| || || || |
Field M.|Silence| |400| || || || |
Field M.|Thunder| |800|800| ||800| ||800|
Field M.|Freeze| |1000|1000|1000| ||1000| ||
Field M.|Weaken|1200|1200| ||1200| |1200| ||
Field M.|Tornado| |1500| |1500|1500| || |1500|
Field M.|Blaze|1600|1600| || |1600|1200| |1600|
Field M.|Sleep| ||2000|2000|2000| ||2000| |
Field M.|Summon|2400| |2400| |2400| |2400| ||2400
Field M.|Thunder+| || |2600|2600|2600| |2600|2600|2600
Field M.|Poison+| || ||2800| |2800|2800| |
Field M.|Curse| ||3000|3000| |3000| || |3000
Field M.|Swap| || || |3200| ||3200|
Field M.|Typhoon| ||3500| ||3500| || |
Field M.|Silence+| || |3600| |3600| || |3600
Field M.|Blaze+| ||3800|3800|3800| |3800|3800|3800|3800
Field M.|All down| ||4000| |4000|4000| |4000|4000|4000
Field M.|Convoke| || || ||5800| |5800|5800
Field M.|Curse+| || || || |6000| |
Field M.|Kinesis| || || ||8000| ||8000
Field M.|Conjure| || || || |12000| |
Field M.|Mix-up| || || || |40000| |
M. Attack|Steal|100| || ||100| || |
M. Attack|Swap|500| || || ||500| |
M. Attack|Drain|1200|1200| || ||1200| ||1200
M. Attack|Fire|2000|2000|2000| ||2000| || |
M. Attack|Sleep| ||3000| |3000|3000| ||3000|
M. Attack|Rust| |4800| ||4800| || |4800|
M. Attack|Curse| |6000| || ||6000|6000| |6000
M. Attack|Clone| ||10000| ||10000| || |10000
M. Attack|Fire+| || |12000| ||12000| ||
M. Attack|Teleport| || |16000|16000| |16000| ||
M. Attack|Zapper| ||18000|18000| || ||18000|
M. Attack|Banish| || |20000| || |20000|20000|
M. Attack|Chiller| || ||26000| || ||26000
M. Attack|Aurora| || || || |38000| |
M. Defense|Repel|100|100|100|100|100|100|100|100|100|100
M. Defense|Repel+|500|500| || || || |
M. Defense|D-Focus|500|500| || || || |
M. Defense|M-Focus| |500| || || || |
M. Defense|Deflect| ||1000| ||1000| || |
M. Defense|Heal|1200| || || || ||
M. Defense|Seal| ||3000|3000| |3000| || |
M. Defense|Deflect+| || || || ||3000|3000
M. Defense|Charm| ||3600| || || ||
M. Defense|Heal+| || |4800| |4800|4800| |4800|4800
M. Defense|Seal+| || ||10000| |10000|10000| |
M. Defense|Heal++| || ||12000| |12000|12000| |
M. Defense|Mirror| || ||18000| || |18000|
M. Defense|Shock| || |20000| || || |20000
M. Defense|Bounce| || || || |28000| |

