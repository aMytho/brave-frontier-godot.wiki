# Level Structure

Brave Frontier contains several naming conventions for a level. We will start from the outside-in.

## Dungeons
The Dungeon is what you see on the map. Each location (Cave, Mansion, Forest, etc.) is a dungeon. The map itself is a *World*, but we don't allow customizing those just yet.

![Map of Mistral](https://github.com/aMytho/brave-frontier-godot/assets/58316242/28c71044-8515-46fd-b710-c0dc6b443f1b)

## Zones
Zones are what most consider a "level". Below lists the initial zones that are available in the Adventurer Prairie dungeon. Each zone has a set amount of stages and costs a set amount of energy.

![The 4 zones of the first dungeon](https://github.com/aMytho/brave-frontier-godot/assets/58316242/ad09567f-5bc0-425c-96e8-d229bf663112)

## Stages
Each stage contains 1-6 enemies to fight. Enemies are just regular units. Once all enemies are defeated, you move to the next stage. When all stages are complete, the zone is over.

![A stage featuring a Redcap and a Squirty unit](https://github.com/aMytho/brave-frontier-godot/assets/58316242/56636f52-150b-4d31-b271-ac1c44bd5a7c)

This information is important for creating [Custom Levels](https://github.com/aMytho/brave-frontier-godot/wiki/Custom-Levels)!