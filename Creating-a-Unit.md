# Creating a Unit

This is one of my personal favorite parts of this project. All unit data is handled via Godot Resources. As a result, no code is required to add a unit! Simply enter the data and align the animations to have a playable unit.

You can create an existing unit that we have not yet added, or a fully custom one! There is no limit.

## Folder Creation
Open the editor and create a new folder in the `Units/Res` directory. This must the unit ID. If you are adding an existing unit, use their ID. If you are adding a custom unit, enter a large number. Anything over 1000 will suffice because we are not implementing that many units.
> There is nothing stopping *you* from implementing that many though...

For this demo, I will add unit 99. You are welcome to create the same, but you should give it a new ID. Feel free to customize the stats and make it as strong (or as weak) as you want. Right click the `Res` folder and create a new folder with your ID.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/a4902254-d606-4c26-b2f0-8a299f656365)

Folder with the new ID.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/f588bc20-382e-497a-80fb-631fd9e0f266)

## Base Stats

We will need to create a new Unit. Right-click the folder and select Create New -> Resource. This will show all resources in the engine. Search for `Unit` and create it.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/a5e2ea61-4631-41e7-9f0e-b11b377ff5d3)

Give it a name that is the same as the ID. Since I'm using 99, I entered that number. This results in a file called `99.tres`.

Double click the Unit file so it opens in the inspector to the right. This will show all of the unit stats. We will begin filling out these fields 1 by one.
![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/a3985d67-ab27-4335-9277-93d2685f0940)

* Unit ID: The unique ID of the unit.
* Data ID: The ID of the resources. Existing units should use their ID. Custom users can enter their own.
* Name: The name of your new unit.

The first entry is self-explanatory. The second is not. The Data ID can be found in several places for existing units. The easiest option is to use the [Brave Frontier Wiki](https://bravefrontierglobal.fandom.com/wiki/Unit_List). This is a list of all the units. Some data **is** missing, but it has most of it. Find your unit and select them. We can see the data ID in the first table.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/a43101c7-e7ea-4491-a824-2ff4f754fbf3)

Another resource is the [Brave Frontier Database](https://joshuacastor.me/bfmt-data/#). This has a ton of game data about the levels and units. I *think* it has everything! Select `Unit` and the Global Server. Update the results. Next, search for your unit and select them. The ID will be listed.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/db189644-9aa5-4df9-b81e-089e1cdf4713)
> Don't be fooled by the category ID. It is only one number off of the Data ID, but it is incorrect!

Now that we have the identifiers listed, begin adding the rest of the stats.

* Element: The elemental type of the unit.
* Gender: The gender of the unit
* Rarity: A number representing the value of the unit in terms of scarcity.
* Cost: The cost of the unit in your squad. This doesn't have any effect (yet)
* Arena Type: This doesn't have any effect (yet)
* Level: The current level. Always use a value of 1 since this is the base unit.
* Max Level: The max level. Since we don't have support for fusion, this just needs to be higher than the base level.
* Is Dead: Must be false (unchecked). This stat is used in the battle scenes.
* Number of Hits: This is how the damage is distributed over an attack animation. For now, add a single element with a value of 100.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/41e6b025-d3b8-4a82-b0ff-85d502406684)

Next we can add the combat stats. These are self-explanatory. However, note that only the HP and attack stats are used in combat. We do plan to add the others over time though.

* HP: Current HP. Set to the value of the Max HP
* Max HP: The total life of the unit.
* Atk: The amount of damage to do in a normal attack.
* Def: Defensive value, unimplemented
* Rec: Unimplemented
* Skills: This will eventually contain the leader and passive talents. For now, leave it as a blank array.

If you are adding an existing unit, use their base stats. This can be seen on the wiki.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/a5c27c92-6334-4a56-8d19-2ef679411e70)

Base stats:

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/10e4e27b-a1f2-4743-8b1e-4bd212b59290)

We have now entered all of the base stats. The final task is to add the animations!

## Animations

This is the most complex part of the process, but it allows for a ton of customization. Most units have a sprite sheet. This contains all of their frames. 

There have been several asset dumps for the game. A decent one is on the BF [Reddit Page](https://www.reddit.com/r/bravefrontier/comments/ucngf1/a_gift_to_the_community_dropbox_link_with_the/). You can download the files and extract the BF Assets folder. This is quite large, but it has more than enough to play around with. Units are ordered by their data ID.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/88c83374-8ddd-4e2b-b281-9b75b55cc22a)

You are searching for 4 files.

* Thumbnail: Shown in the units page.
* Full: Shown on the unit properties page.
* Battle: Shown on the home page.
* Animations: The sprite sheet.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/57ba04cb-72b9-4935-bd77-e3005d39686c)

Add these files to the folder for the unit. Drag the Battle, Full, and Thumbnail images to their respective entries of the resource.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/12bbee0e-02f6-46bd-9cc7-3df30d64cc51)

> Have you saved recently? CTRL+S is always a good idea!

We will continue unit creation in our [Animation Tutorial](https://github.com/aMytho/brave-frontier-godot/wiki/Unit-Animations). The unit will not load until these are complete. 