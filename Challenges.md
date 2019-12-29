# DerpySkyblock - Challenges
![IMG](https://i.imgur.com/3F1LM9I.png)

***
Challenges are located in _serverfolder\plugins\derpySkyblock\config.yml_
at the section named "CHALLENGES"

```
Challenges:
  0: -- Doesnt matter what this says, just used to separate challenges
    display: IRON_PICKAXE - The item displayed in the challenge inventory
    name: Miner - The name of the challenge (Cannot be a duplicate)
    type: MINE - Challenge Type
    material: COBBLESTONE - What block is mined for the challenge
    amount: 250 - The amount of blocks of the material type that need to be mined
    reward_type: MONEY - The Reward Type
    reward: 1000.0 - The reward that is given to the player
```
### Reward Types
* MONEY
* MATERIAL

There are two reward types: Money and Materials\
upon completing a challenge, if money is the selected reward type, the player will be given
the amount specified in the reward section,\
_reward_type: MONEY_ - Specifies reward\
_reward: 500.0_ - Amount which is given ($500)\
if the selected type is material, the player will be given the material with the name in the reward section, followed by the amount, separated by a semicolon ":"\
_reward_type: MATERIAL_ - Specifies reward\
_reward: DIAMOND:5_ - specifies a diamond is the reward, then how many diamonds (separated by a semicolon)\

**Examples:**\
_MONEY:_
```
Challenges:
  0: -- Separater
    display: IRON_PICKAXE -- What displays in the challenge inventory
    name: Miner -- Name of the challenge and how they are stored (Cannot be duplicate)
    type: MINE -- Specifies the type
    material: COBBLESTONE -- Specifies the material needed to be mined
    amount: 250 -- Specified the amount of the material that needs to be mined
    reward_type: MONEY -- Specifies what is given
    reward: 1000.0 -- Specifies how much is given of the reward ($1000)
```
_MATERIAL_:
```
Challenges:
  0: -- Separater
    display: IRON_PICKAXE -- What displays in the challenge inventory
    name: Miner -- Name of the challenge and how they are stored (Cannot be duplicate)
    type: MINE -- Specifies the type
    material: COBBLESTONE -- Specifies the material needed to be mined
    amount: 250 -- Specified the amount of the material that needs to be mined
    reward_type: MATERIAL -- Specifies what is given
    reward: STONE:64 -- Specifies the material, then how much of it (material:amount)
```
### Challenge Types
* MINE
* SLAY
* ISLAND_LEVEL

There are three challenge types: Mine, Slay and Island Level\
these specify what the player must do to progress the challenge such as killing a mob or mining a block\
this also states how the challenge is read from the configuration, a challenge with the type "MINE" will only read the "material" and not "mob" or "level"\

**Examples:**\
_MINE:_
```
Challenges:
  0: -- Separater
    display: IRON_PICKAXE -- What displays in the challenge inventory
    name: Miner -- Name of the challenge and how they are stored (Cannot be duplicate)
    type: MINE -- Specifies the type
    material: COBBLESTONE -- Specifies the material needed to be mined
    amount: 250 -- Specified the amount of the material that needs to be mined
    reward_type: MONEY -- Specifies what is given
    reward: 1000.0 -- Specifies how much is given of the reward
```
_SLAY:_
```
Challenges:
  0: -- Separater
    display: IRON_PICKAXE -- What displays in the challenge inventory
    name: Hunter -- Name of the challenge and how they are stored (Cannot be duplicate)
    type: SLAY -- Specifies the type
    mob: ZOMBIE -- Specifies the mob needed to be slain
    amount: 250 -- Specifies the amount of the mob that needs to be slain
    reward_type: MONEY -- Specifies what is given
    reward: 1000.0 -- Specifies how much is given of the reward
```
_ISLAND_LEVEL:_
```
Challenges:
  0: -- Separater
    display: IRON_PICKAXE -- What displays in the challenge inventory
    name: Expansionist -- Name of the challenge and how they are stored (Cannot be duplicate)
    type: ISLAND_LEVEL -- Specifies the type
    level: 250 -- Specifies what a players island level must be to complete the challenge
    reward_type: MONEY -- Specifies what is given
    reward: 1000.0 -- Specifies how much is given of the reward
```