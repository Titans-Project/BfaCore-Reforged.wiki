![](https://www.zupimages.net/up/21/45/92d4.png)

Welcome to the BfaCore-Reforged wiki !


## Pull requests
* **Respect the update commit names.** 

✔️ `Spell/Player : Fix Mage fireball damage` or `Core/Garrison : Update typo`

❌ `Warlock spell corruption don't have good damage` 

***
* **Don't mix multiple pull requests.**

The objective is to keep a homogeneity in the commits to find a fix more easily.

❌`Fix Warlock spell "corruption" + update Fireland + fix Allied races crash` 

✔️`Fix Auchindoun start + fix Tuulani text + update Azzakel boss spells` and `Spells/Warlock : Fix Warlock spell "corruption"` and `Script/Fireland : Fix crash`

***


* **Respect the update SQL file names** : `date_nametable_correctiontype_xxx_subject.sql`

  * **date :** _year/month/day_
  * **nametable :** _auth, char, hotfixes or world_
  * **correctiontype :** _fix, update, sniff, ..._
  * **xxx :** _name of dungeon, name of boss, name of quest, ..._
  * **subject :** _gameobject, spell, creature, ..._

**Ex :**  `10_11_2021_world_Fix_Auchindoun_gameobject.sql`

***

* **Add the coryright project typo _"BfaCore Reforged"_ to your file.**
```
/*
**************************
*    BfaCore Reforged    *
**************************
*/
``` 

* ***(Not required)* Add "credit" with your name after the coryright.** 
``` 
-- Credit : name
```

***

## Download
* Database : [Release](https://github.com/Boralus-Project/BfaCore-Reforged/releases)
* Client Data : [Discord](https://discord.gg/nVGjwVBD9A)
* Client : [Discord](https://discord.gg/nVGjwVBD9A)