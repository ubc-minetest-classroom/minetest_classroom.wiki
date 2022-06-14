1. Ensure that the UBC Map mod is installed [https://github.com/pauldpickell/UBC_Campus_Minetest_Map](https://github.com/pauldpickell/UBC_Campus_Minetest_Map)
2. Ensure that you have proper permissions `/grant [username] teacher`
3. Check that the UBC Map mod is registering a realm template named "UBC" `/realm schematic list`
4. Load the UBC realm template `/realm schematic load ubc`
5. Determine the realm ID of the new UBC realm `/realm list`
6. Set the new realm as spawn `/realm setspawnrealm [UBC Realm ID]`