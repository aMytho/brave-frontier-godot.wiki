# Custom Levels
Creating a custom level is a great way to learn the about Godot Resources (and a good introduction to the engine itself!).

> Before reading this page, you should learn about [Level Structure](https://github.com/aMytho/brave-frontier-godot/wiki/Level-Structure)

## Creating A Level

Open the project and head to the folder `res://Area/Areas/Mistral/AdventurePrairie/`. If you wish, you may open and run the `res://Area/World/mistral.tscn`. Don't open any dungeons.

## Creating a Zone

> For this tutorial, we will be adding our zone to the Adventure Prairie dungeon. You can make your own, but you will have to manually connect a Dungeon button to your new dungeon. This is a simple task, but required GDScript. This process will be simplified soon!

We will start by creating our zone. Right click the "Zones" folder and click `Create new -> Resource`.
![Create new resource](https://github.com/aMytho/brave-frontier-godot/assets/58316242/71925ffb-1ec9-4cba-905a-98e2999a7d33)

This will open a box showing **all** the resources. There are a ton! For our level, we need to find the Zone resource. Search for it in the box and select it.
![A zone resource](https://github.com/aMytho/brave-frontier-godot/assets/58316242/1c7792a5-7857-42a4-bb53-26c90b6ea0d2)

Next, enter a name and location. You should store it in the `Zones` Folder. The name can be anything you want, provided you don't overwrite another zone!

![Zone folder placement](https://github.com/aMytho/brave-frontier-godot/assets/58316242/963ef0a9-4149-46ea-8268-018542e895b2)

This should open the zone editor in the right panel. If this doesn't happen, double click the zone in the file system panel on the bottom left of the engine.

![Zone selection](https://github.com/aMytho/brave-frontier-godot/assets/58316242/e7a64bcb-e255-4ff9-9b77-d4c83d81e593)

## Editing A Zone
Every field needs to be filled in for the zone to load properly. Failing to do so will cause a crash. Below lists the requirements for each field.
- ID: A unique number representing the scene. This should be unique across the project! 100 will work fine.
- General
- - Name: The name of the zone. This is displayed on the dungeon screen.
- - Description: The description of the zone.
- - Energy: How much energy it costs to attempt this zone.
- - Stages: The stages of the zone. Leave blank for now.
- - Can Be Visible: If false, this level will never show up in the level selector. **Set it to true**.
- - Require Past Completion: If true, this level will only appear in the level selector if the previous stage is completed. The order is determined by the dungeon that is housing this zone.
- - Is Complete: A boolean value that is modified by the engine automatically. This should always be false. However, you may want to set it to true if you are needing to test a specific level after it. *Note that the engine will modify this value when the level selector is running. The resource in the godot project files will always show as not complete, **even if you have completed it**.*
- Assets
- - BG: This is the background of the stage. You can upload your own, or choose the background in the `Assets` folder.
- - Music: The music for the combat stages. You can upload your own, or choose one in the `Assets` folder.
- - Boss Music: The music for the last stage (or any stage marked as the boss). You can upload your own, or choose one in the `Assets` folder.
- Risk / Reward
- - Difficult: A number representing the difficulty of the stages. Doesn't do anything (yet)
- - Xp: The amount of XP to award on completion.
- - Karma: The amount of Karma to award on completion.
- - Zel: The amount of zel to award on completion
- Cutscenes
- - Beginning Cutscene: The beginning cutscene. Leave blank for this tutorial.
- - Ending Cutscene: The ending cutscene. Leave blank for this tutorial.

## Creating Stages
We need to design our stages. This must match the number of stages specified above. Right click the `Stages` folder and create a new resource. This time, create a `Stage`.

![Creating a stage](https://github.com/aMytho/brave-frontier-godot/assets/58316242/b3108523-3b82-4509-83ae-108f05f8a0bf)

Save it in the `Stages` folder, and give it a name that is one number higher than the highest number. Technically, you can enter any name (even non-numbers), but we may use these as identifiers similar to our unit system. If we make that decision, this will save you future work. My project has **many** stages, so I will enter 20. Once created, open the stage in the right inspector panel.

![Naming a stage](https://github.com/aMytho/brave-frontier-godot/assets/58316242/71989aea-0b37-4c8f-9798-ab17e33ff0e9)

## Editing Stages
Editing a stage is similar to editing a zone. Enter the following properties:
- General
- - ID: This should match the name of the file. If you chose a non-integer name, select a high number that is unused. 100 is fine.
- - Is Boss: Don't check this unless you want to fight the boss first!
- - Monsters: Leave blank for now
- Mimics
- - These properties don't yet do anything, leave blank!

## Summoning Monsters

This is the fun part! We can summon any monster from the game, but there are a few restrictions.
1. You can only summon a unit that exists in the project.
2. The unit **must** have its required animation. They are Idle, Attack, and Travel.
3. You can summon a minimum of 1 unit and a maximum of 6.

Click on the Monsters Array. Next, Add 6 elements. Each stage must have 6 elements, even if you have less monsters in a stage.
![Adding placeholders](https://github.com/aMytho/brave-frontier-godot/assets/58316242/bfb61504-3b29-46d0-b36a-dbe00ec6575e)

The element corresponds to a position on the field. From top to bottom, the right column is 1,2,3, and the left column is 4,5,6. Add a unit to the first (0) position. To do so, click the <empty> area, and select "Quick Load". This will show you all of the units in the project! Simple search for the ID you want, but remember the above restrictions. I will select Selena (5).
> If you don't see the unit you want, try adding it via the "Load" button. Not all valid units show up in this menu, and some invalid ones appear instead!

![Select slot](https://github.com/aMytho/brave-frontier-godot/assets/58316242/d3d779ec-d254-4cdd-9174-cd25920c0e38)

Once selected, they will appear in the array. Create 2 additional zones using the above steps. 
![Selena as a monster](https://github.com/aMytho/brave-frontier-godot/assets/58316242/90d7531c-0357-4a9b-b022-08b0cd1a1de8)

## Adding the Monsters
Return to our Zone file by double clicking it in the file system. Click the "Stage" array, and add our stages. In the example, I added the same zone 3 times. This is valid. However, if you use the same zone you **must** right click it in the array, and select "Unique". If you don't do this, the units will share the same HP pool across stages. This will likely crash the project at some point.
![Adding stages](https://github.com/aMytho/brave-frontier-godot/assets/58316242/23be409b-09d0-4903-af4d-0db657959f85)

## Testing the Zone
The last step is to add the Zone to the dungeon and test it. Select the `Adventure_prairie.tres` resource. Add in your Zone.
![Adding a zone](https://github.com/aMytho/brave-frontier-godot/assets/58316242/a9bc6a44-966d-4379-aea9-48e28ca7145b)

Finally, load the project and click on the dungeon in game. It should appear and be fully playable. If you have questions, create an issue for support!

![It worked!](https://github.com/aMytho/brave-frontier-godot/assets/58316242/d49f2a47-07b0-480b-96a3-5078e84222f8)

![Custom Stage](https://github.com/aMytho/brave-frontier-godot/assets/58316242/53e3d882-fc86-4cb3-a5c3-6fd971085911)
> No background or music was specified in the above image.
