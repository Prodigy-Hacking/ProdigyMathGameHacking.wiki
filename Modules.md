# List of `temp1.object.n.c` modules.

## 0️⃣ __**Instance Module**__
This module contains the game instance and the prodigy instance.

**Export:** `a`

**Uses:**
```js
[[module]].a.instance // { game: [[GAME]], prodigy: [[PRODIGY]] }
[[module]].a.instance.prodigy;
[[module]].a.instance.game;
```
## 1️⃣ __**Polyfill Module**__
This module contains internal typescript polyfills and methods.

**Export:** Module class.

**Uses:**
```js
[[module]].__assign;
```
## 2️⃣ __**Unknown Module**__
This module has a lot of properties. Some are functions, and others are objects.

**Export:** `A-Za-z`, `(a-j)b`

**Uses:** N/A
## 3️⃣ **__Transformation Utility Module__**
The `a` half of the module is an enum containing `UserID`, `ClassID`, `Grade`.

The `b` half of the module is a collection of utilities, such as `[[module]].b.convertItemToIcon`

**Export:** `a`, `b`

**Uses:**
```js
[[module]].b.convertRarityToText(4); // "Legendary"
[[module]].b.getObject("{}"); // {}
```
## 4️⃣ **__Game Container Object Keys Module__**

This module contains an enum of the gameContainer accessible objects.

**Export:** `a`

**Uses:**
```js
[[module]].a.AssetLoader; // "AssetLoader"
[[module]].a.Items; // "Items"
[[module]].a.JWTAuthenticationProvider; // "JWTAuthProvider"
```
## 5️⃣ **__Constants__**
Some constants. These aren't *the* game constants.

**Export:** `a`

**Uses:**
```js
[[module]].a.DIALOGUE_LETS_GET_TO_WORK; // 928
[[module]].a.DROP_BLOCK; // "droppingaBlock"
```
## 6️⃣ __**Lodash**__
This is literally lodash.

**Export:** `Lodash`

**Uses:**
```js
[[module]].eq(1, 1); // true
[[module]].zip([1, 3], [2, 4]); // [[1, 2], [3, 4]]
```
## 7️⃣ __**Game Constant Module**__
This module contains the game constants, and many functions for changing the game constants.

`a` is identical to `b`.

**Export:** `a`, `b`

**Uses:**
```js
[[module]].a.constants; // Game constant object
[[module]].a.setGameConstant("GameConstants.Debug.EDUCATION_ENABLED", false);
[[module]].a.setKillGore(true); // Changes the game constant "GameConstants.Build.KILL_GORE".
[[module]].a.EARLY_ZONE_LOCK_REQUIREMENT_ID; // 11
```
## 8️⃣ __**Phaser Easing Module**__
This module contains easing functions for phaser.

**Export:** `a`

**Uses:**
```js
[[module]].a.Power0(10); // 10
[[module]].a.Power1(10); // -80
[[module]].a.Bounce.Out(10); // 2108.2798
[[module]].a.Elastic.InOut(-10); // -3.0385816786431356e-64
```
## 9️⃣ **__Game Data Module__**
This module contains the game data, and many functions that use the game data.

**Export:** `a`

**Uses:**
```js
[[module]].a.data; // the game data
[[module]].a.getItem("outfit", 10); // returns the outfit with id 10
[[module]].a.drops; // array of item drops
```
## 1️⃣0️⃣ **__Unknown Module__**
We aren't sure what this module does yet.

**Export:** `A-C`, `a-z`

**Uses:** N/A