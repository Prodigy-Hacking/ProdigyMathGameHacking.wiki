**This article is a stub. Please [add more info](https://github.com/PatheticMustan/ProdigyMathGameHacking/wiki/Code-Docs/_edit) to help expand it**

This is documentation for what each code does

## Basics
All scripts (except QI) lie inside of `PIXI.game.prodigy`, or rarely `PIXI.game`
### Example
If you were trying to access the player class, you would access `PIXI.game.prodigy.player`

## Codes

### Miscellanous
**[All Items](https://github.com/PatheticMustan/ProdigyMathGameHacking/blob/master/hacks/InfiniteGear.js)**

`for (let PetLoopTest = 0; PetLoopTest < PIXI.game.prodigy.player.kennel.data.length; PetLoopTest++) {PIXI.game.prodigy.player.kennel.data[PetLoopTest].level=100};` Levels all your pets to level 100

`PIXI.game.prodigy.player.backpack.data.spellRelic=[]; x = PIXI.game.state.states.Boot._gameData.spellRelic; for (i in x) { PIXI.game.prodigy.player.backpack.data.spellRelic[i] = {"ID": x[i].ID, "N": 1} };` Give player all relics

### debug (debugMisc, debugQuests, etc)
`PIXI.game.prodigy.debugMisc.setLevel(15)` Set your level to level 15

`PIXI.game.prodigy.debugQuests.unlockAcademy()` Unlock the Academy

`PIXI.game.prodigy.debugMisc.getAllPotions()` Gives every potion

`PIXI.game.prodigy.debugMisc.setGameSpeed(10)` Sets game speed


`PIXI.game.prodigy.debugMisc.getCubes(99); PIXI.game.prodigy.create.conjureCubeButton();` Give 99 conjure cubes

`PIXI.game.prodigy.debugMisc.drDino()` Gives player all fossils in Dyno Dig Oasis. saves after reloading.

`PIXI.game.prodigy.debugMisc.getAllPets()` Unlocks every pet in Prodigy

### player

_NOTE: While a fair amount of knowledge of this class exists, not everything is known._

`player.tt`

 Player membership data **Example**: `PIXI.game.prodigy.player.tt = true;`

`player.data`

Stores player's data

`player.data.level`

Stores player's level. **Example**: `PIXI.game.prodigy.player.data.level = 100;`

`player.data.gold`

Stores player's gold. **Example**: `PIXI.game.prodigy.player.data.gold = 999999;`

`player.data.battleCounter`

Stores player's count of battles. Can be used to get into the acadamy early **Example**: `PIXI.game.prodigy.player.data.battleCounter = 15;`

`player.data.hp`

Stores player's HP. Can be used to get higher hearts. **Example**: `PIXI.game.prodigy.player.data.hp = 99999;`



