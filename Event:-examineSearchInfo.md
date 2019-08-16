Fires whenever you view someone's search info (the window with their search comment and job levels).
# Structure Overview
```
{
    world: string | number,
    fc: string,
    searchComment: string,
    classJob: Map
}
```
### Structure properties
* `world` - The player's home world. Not all worlds have been mapped to IDs, so for some worlds (a couple on Chaos/Light, several on Elemental, all of Mana/Gaia) this field will contain a number instead. World IDs are currently maintained [here](https://github.com/karashiiro/node-machina-ffxiv/blob/master/models/examineSearchInfo.js).
* `fc` - The player's FC. If they do not belong to an FC, this string will be empty, but it will still exist.
* `searchComment` - The player's search comment.
* `classJob` - A Map object containing the player's class and job levels, keyed by the class or job abbreviation. Access it with `classJob.get(abbreviation)`. If this value is 0, they do not have the class or job unlocked.