# Adding Units

In the base game, we had to summon or acquire units from levels. Since we only have a small set of playable levels, we have made a dev menu to instantly add a unit to your team! This is helpful for testing, or for fun 😄 .

## Accessing the Menu

The menu is located on the unit submenu.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/507ccc12-e452-4534-8672-c150127ae7ed)


This menu will display all of the units that are marked as "playable". They will have the required stats and animations.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/723bc9ef-f360-4cb4-8204-ddfd0bc2b7d2)


Click on a unit to add them to your inventory. No message will be shown, but if you navigate to your "View Units" page, you will see the result.
If you want to add units to this page, you can do so by editing the `playable_units` array in the `add_units` scene. Add the Unit ID of the new unit.

![image](https://github.com/aMytho/brave-frontier-godot/assets/58316242/1f1d6f10-f999-4e7c-b23c-3577db6d8d0e)


If you don't mind working with SQL, you can manually add the unit via an SQL query. You are required to enter the account ID (who owns the unit), and the rest of the unit properties. At the time of writing we only use the stats from the Godot Resource, but we will switch to these once fusion is available.

Example GDscript SQL statement:
```gdscript
Database.query(
		"INSERT INTO units (account_id, unit_id, level, hp, atk, def, rec) VALUES (%s, %s, %s, %s, %s, %s, %s)"
		% [ActiveAccount.id, unit.unit_number, unit.level, unit.HP, unit.ATK, unit.DEF, unit.REC]
)
```
> ActiveAccount.id is the account ID, unit is the unit to be added.
