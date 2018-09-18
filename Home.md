## # Road Map for tests:
* Checking investigations generated match what the editor says.
* Figuring out the missing values Y0 Y3 X0 and if the question mark values are in fact what I'm labelling them as (Size, Defence, Bonus Boxes).
* Figuring out the numerical formula for zenny rewards (individual monster or threat based, easy to check with the zenny bonus fixed).
* Figuring out the numerical formula for boxes (both tempered and non tempered).
* Checking the limits of illegality on the save file. The game won't let you take quests outside the values the editor hands you but some combinations will break the game, documenting this iss of upmost importance.

## Rules we need to verify will either crash the game or not let you load into the file or investigation:
* High Rank only monsters on low level investigations
* Low Rank investigation in elder recess
* Tempered investigation with no tempered monsters
* Tempered invesstigation with tempered monsters not on the first slot
* Tempered investigation with tempered monsters on the first and third slot (both Hunt 1,2,3 objectives)
* Non tempered investigations with tempered monsters
* Monsters on illegal areas
* More than one copy of a monster
* Elder dragons with non empty slots on the second and third
* Wildlife with elder dragons
* Wildlife with tempered monsters
* Wildlife with tempered rank but no tempered monsters
