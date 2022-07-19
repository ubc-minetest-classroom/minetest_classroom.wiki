# Definitions
* Realm: A distinct map where select players and simulations take place.
* Schematic: A pre-made realm blueprint defining area, node placement, any special functionality, and a spawn location.
* Spawnrealm: The realm in which new players start.



# Introduction
Hello! This step-by-step "recipe" book will help you learn how to configure and use the Minetest Classroom realm system. You can use this resource in two ways. You can either start from the beginning of this page and work your way through each successive tutorial, or, if you already what you'd like to do, you can follow that section.

Most commands in the realm system require the 'teacher' privilege (among others). If you do not have the required privilege for a command, it will outline which privilege you are missing. If you are playing on an online server, please ask an appropriate server administrator to help you with this. If you are playing single player, you should execute the command `grantme teacher` and `grantme teleport` or `grantme all`

# List available realm commands
To get started, let's first look at all available commands. 
To see all commands available on the server, execute the command `/help`.

To see all available realm sub-commands, execute the command `/realm help`. To see parameters for any realm sub-command, execute the command `/realm help <sub-command>`.

# Creating a new realm
To create a new realm, you can either use the controller for teachers, new command, or load a pre-defined realm. We will cover all three in this section.


## Creating a new classroom realm via the "controller for teachers"
Find the "controller for teachers" from your inventory into your hotbar. Left click anywhere to pull up the selection menu. Press the button that says "manage classrooms". Enter your information and press "create new classroom". 

Take note of the access code in the "your classrooms" dialogue box. You will provide this to students.

## Creating a new realm via command
To create a new realm via command, execute `/realm new [name] [sizeX] [sizeY] [sizeZ]`. Name and size parameters are optional.

## Creating a new realm from a template
Firstly, determine and confirm the code of the schematic you'd like to import. To list all installed schematics, execute `/realm schematic list`. Each schematic has a code listed on the left side of the chat print-out. For this example, we will use the schematic with code `shack`.

Next, execute the command `/realm schematic load <code>` where <code> is the code of the schematic you'd like to import.

# Listing all realms
Sometimes it's useful to know which realms exist and their ID's. To retrieve a list of all realms, execute `/realm list`. The name of each realm is listed on the left, and its ID on the right.

# Teleporting to a realm by command
To teleport to a realm, you can either execute the command `/realm tp <realmID>` or `/teleport <realmID>`.

**Note:** Both commands require the `teleport` privilege. Please see the introduction if the command says you do not have the required privilege.

# Setting the spawn point of a realm
The spawn point is the location which players start at when moving into a realm or after dying while in that realm. While standing in a realm, you can execute `/realm setspawn` to change the spawnpoint to where you are currently standing

# Setting the spawn realm
**NOTE:** This should only be changed by/with permission from the server administrator. 

To change the main hub where players start, you can execute the command `/realm setspawnrealm <realmID>`, where realmID is the ID of the new spawnrealm. 



 
