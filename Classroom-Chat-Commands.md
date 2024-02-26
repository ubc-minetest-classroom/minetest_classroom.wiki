The following chat commands provide some limited information and functionality, which is primarily intended for debugging. Most of the features listed below are also directly implemented in the the Teacher Controller and Student Notebook tools, so there is no need to rely on these unless you prefer to work in the chat environment for some tasks.

**Key:**
* <> indicates required parameter
* [] indicates optional parameter
* () | () indicates alternate useages

### `classroom help`

*  **What it does:** Lists registered classroom sub-commands shown below.

*  **How to use it:** `\classroom help`

### `classroom new <name> [<sizeX>] [<sizeY>] [<sizeZ>]`

*  **What it does:** Creates a new classroom with the given dimensions. If dimensions are not supplied or they are smaller than 80, then the default of sizeX=80, sizeY=80, and sizeZ=80 will be used. When the classroom is created, a unique classroom ID is assigned and returned in the chat that can be used with other classroom sub-commands.

*  **How to use it:** `\classroom new myclassroom 100 100 100`

### `classroom delete <classroomID>`

*  **What it does:** Deletes the metadata table for the given classroom ID and removes all nodes and associated node metadata and entities registered with the given classroom ID. The spawn classroom cannot be deleted, but it can be modified.

*  **How to use it:** `\classroom delete 2`

### `classroom list`

*  **What it does:** Lists all classroom names and IDs that are currently registered and prints them in the chat. 

*  **How to use it:** `\classroom list`

### `classroom tp <classroomID>`

*  **What it does:** Teleports the player to the spawn location in the given classroom ID. If the classroom is not joinable, then the player will receive an error.

*  **How to use it:** `\classroom tp 2`

### `classroom setspawnclassroom <classroomID>`

*  **What it does:** Sets the given classroom ID as the default spawn classroom where players will be placed when they join the server for the first time. The spawn classroom cannot be deleted, but it can be modified. All players always have access to the spawn classroom.

*  **How to use it:** `\classroom setspawnclassroom 2`

### `classroom setspawn`

*  **What it does:** Sets the player's current position as the spawn location for the classroom that the player is currently in. Note that you can also change the spawn location of the spawn classroom (see above). There is only one spawn classroom, but all classrooms have a spawn location that can be modified by this sub-command. The spawn location is updated only for the classroom that the player is currently in.

*  **How to use it:** `\classroom setspawn`

### `classroom category (set <classroomID> <category>) | (list)`

*  **What it does:** Either sets the classroom ID to the given category string or lists the valid category strings that classrooms can be set to. The classroom category is part of the classroom metadata table that controls who can view and join the classroom from the Teacher Controller and Student Notebook tools. Note that teacher players can always join all classrooms, so these categories mostly control how other players can interact with the classrooms. The following are the valid category strings: `spawn`, `restricted`, `private`, and `classroom`. The spawn classroom is the only classroom that is defined with the `spawn` category. The `restricted` category is used to limit which players can view and join the classroom. The `private` category creates a private classroom that only the player and any registered teachers may view and join. The `open` category exposes a classroom to all players on the server and allows anyone to view and join it (this is the default). When a classroom is created or modified with the `restricted` category, an empty whitelist is created for the classroom. Initially, the whitelist only allows teacher players to join the classroom. Players can be added to the whitelist for a `restricted` classroom, but only after they have joined the server and the update must be done manually. Once a player is added to the whitelist, the restricted classroom will appear in their list of available classrooms to join.

*  **How to use it:** `\classroom list` or `\classroom set 2 private`

### 

*  **What it does:** 

*  **How to use it:** 

### 

*  **What it does:** 

*  **How to use it:** 

### 

*  **What it does:** 

*  **How to use it:** 

### 

*  **What it does:** 

*  **How to use it:** 

### 

*  **What it does:** 

*  **How to use it:** 


`classroom delete <classroomID>`

`classroom setspawn`

*  What it does: 
*  Example use: 


`classroom tp [ID]`

*  What it does: 
*  Example use: 

`classroom info [ID]`

*  What it does: 
*  Example use: 

`classroom new [realm name]`


*  What it does: 
*  Example use: 

`classroom schematic [list | save (ID) | load (schematic ID)]`

*  What it does: 
*  Example use: 

`classroom setspawnrealm [ID]`

*  What it does: 
*  Example use: 

`classroom delete [ID]`

*  What it does: 
*  Example use: 

`classroom walls [ID]`

*  What it does: 
*  Example use: 

`classroom list`

*  What it does: 
*  Example use: 

`classroom define [name] [pos1X] [pos1Y] [pos1Z] [pos2X] [pos2Y] [pos2Z]`

*  What it does: 
*  Example use: 

`classroom cleanup`

*  What it does: 
*  Example use: 