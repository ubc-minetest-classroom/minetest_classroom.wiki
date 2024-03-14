# Navigation

[![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/e01d143e-588b-4486-9717-5bb017a58108)](#Classrooms)
[![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/f9fc7d75-61a6-47a7-ba24-a115296d413b)](#Map)
[![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/e377fff4-cfe4-4c24-b770-5810c7c90771)](#Players)
[![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/2e451aa4-2c79-42ba-a7be-f82d1db222ad)](#Moderation)
[![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/64865d40-f238-4f33-940d-855fd07bf0e5)](#Reports)
[![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/843a403d-93d0-42d3-81b0-69d8ba123080)](#Help)
[![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/2802288f-6fc6-48cb-b788-ceae65ad4f93)](#Server)

# Classrooms

## What is a classroom?

A classroom is a virtual world that players can join in Minetest Classroom. Classrooms contain players, entities, and nodes, which are further described by privileges and other metadata. When a player joins a Minetest Classroom server for the first time, they are placed into the spawn classroom. If there are other classrooms available, then they will appear in Student Notebook tool and the player can teleport to those other classrooms. Teachers can create and edit classrooms through the Teacher Controller tool. 

## Creating a Classroom

From the Teacher Controller tool, navigate to the "Classrooms" tab at the top or click the "Classrooms" button on the right.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/73525a14-13ed-4122-bece-652d9074c038)

On the left panel, you will find all of the available classrooms and you have options to teleport, edit, or hide the classroom selected in green. On the right panel, you will see options for creating a new classroom. There are different modes for creating classrooms, which will expose different menu options. 

### Classroom Types

#### Classroom 

`Classroom` is the default classroom type, which is a classroom that is publicly available for any player to join. When you create a classroom with the type `classroom`, all players on the server will be able to see the classroom and join it from the Student Notebook tool.

[To top of page ↑](#Navigation)

#### Spawn

`Spawn` is a special type of classroom that defines the default classroom that a player joins when they first join the server. The spawn classroom is also the fall-back classroom that a player is moved to in case there is an error or in case the classroom that the player is currently in is moved, hidden or deleted by a teacher. A default spawn classroom is already created when you first start the Minetest Classroom game. When you create a classroom with the type `spawn`, the previous classroom that was defined as the spawn will be turned into a regular classroom of type `classroom`. The game always requires a spawn classroom to be defined and only one spawn classroom can be defined at any given time.

[To top of page ↑](#Navigation)

#### Private

`Private` is a classroom type that is not publicly available. Student players will not see private classrooms or join them, however, all other teacher players can see all private classrooms and join them. Private classrooms can be used to test or create draft worlds that you do not want students to view.

[To top of page ↑](#Navigation)

### Ground

There are several modes for creating the type of ground that you want in the classroom. 

#### Flat

`Flat` will create a flat ground. With this option, you can also choose the textures for the nodes that you want to appear on the surface and also below the surface. Note that all nodes that are registered at the time the game was started are made available in the lists. The registered nodes are organized alphabetically by mod name. When you select a node from either list, a preview of the texture will appear to the right. The default node for the surface is `default:dirt_with_grass` and the default node for the fill is `default:dirt`.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/5dd0c184-97ed-4b2c-918d-2fd1cd51ef44)

You can also specify a fill depth. A fill depth of 0 will result in only the surface node texture being placed, the fill node texture is ignored. If you want a completely empty classroom, you can choose a fill depth of 0 and set the surface node texture to `air`.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/e0533f32-e14d-4982-a05b-bc917c829f01)

You can create a water world by setting both the ground surface and fill to `default:water_source`.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/daced56b-f374-45c9-9bc9-e1981d8cd81c)

[To top of page ↑](#Navigation)

#### Random

`Random` will create a random ground surface using perlin noise. You specify a random seed and a sea level value. The random seed is used to recreate the same random terrain again. The sea level value is used to add a water level to the classroom and the value corresponds to the number of nodes above the bottom of the classroom.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/691de0ab-4870-417c-a976-e2c10ab1e246)

You can experiment with your desired sea level by raising or lowering the value while maintaining the seed value.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/f5a1d590-515a-4db4-8d99-8d9dab51d8e6)

[To top of page ↑](#Navigation)

#### Schematic

`Schematic` makes use of the Minetest World-Edit mod's ability to export groups of voxels as a schematic file (.mts). Schematics are one way that classrooms can be saved or exported from the game. If you have previously exported a classroom as a schematic, then you can load that schematic into a new classroom in your game with the `schematic` option. There are some example schematics that can be loaded and you can add others in the path `~[your_minetest_path_here]\games\minetest_classroom\mods\mc_worldmanager\maps`. Any schematic files that are in this directory when the game is started are made available from the `schematic` option drop down menu. Schematics provide an alternative way to manage and back up classroom data outside of the game. 

Schematics also have a configuration file (.conf) with the same basename that contains some metadata used by Minetest Classroom in order to create the classroom correctly. For example, the configuration file below defines the classroom dimensions, name, and spawn location as well as the author and in this case map coordinate information that is used for real-world navigation of this particular digital twin of the University of British Columbia Malcolm Knapp Research Forest:

```
schematic_size_y = 250
schematic_size_x = 514
schematic_size_z = 514
spawn_pos_z = 256.5
spawn_pos_y = 2
spawn_pos_x = 256.5
name = mkrf_rgb
format = old
author = singleplayer
utm_zone = 10N
utm_easting = 533244
utm_northing = 5464244
```

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/32b15628-fe57-4095-8140-3d860d9c1584)

[To top of page ↑](#Navigation)

### Decorator

Decorators provide options for programmatically placing nodes above the ground surface.

#### None

`None` will result in placing nothing above the ground surface. With this option, you will get a classroom that only has the ground surface and fill that you defined earlier. 

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/40004b4c-cd67-408a-b7b4-2e4b4aa525c8)

[To top of page ↑](#Navigation)

#### OpenStreetMap

`OpenStreetMap` will retrieve data from the crowd-sourced OpenStreetMap web site and place those features on top of your ground source. This method provides a simple option for creating a digital twin using real-world geographic data. You need to specify a real geographic bounding extent using latitude and longitude for the area that you want to map. A default bounding extent representing the Forest Sciences Centre at the University of British Columbia are displayed, which you can use to test with. Once you have entered the coordinates for your area of interest, click the `Fetch OSM Data` and wait a moment.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/9e56c011-42d7-4aaa-b934-ea423916a928)

Depending on the size of the area and the density of features mapped, it could take a few seconds or minutes for the request to complete. Please be patient for a moment, then try scrolling down. If the request was successful, you will see a summary of how many features were returned within the bounding extent.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/cab524e3-f1ec-4e13-925a-ff4267f46e30)

When using the `OpenStreetMap` decorator, any previously defined dimensions for the classroom are discarded/ignored and new dimensions are calculated to fit the requested area and you are shown the new dimensions of the classroom required to hold the features in your area of interest. In the example above, the requested classroom size is automatically adjusted to `{x=206, y=160, z=165}`. Internal calculations are performed in order to convert 3D coordinates of latitude/longitude into 2D map coordinates using the Universal Transverse Mercator projection, so that the data can be viewed in Minetest.

With data in hand, you can now define the types of Minetest nodes that will be used to represent the OpenStreetMap [nodes](https://wiki.openstreetmap.org/wiki/Node) and [ways](https://wiki.openstreetmap.org/wiki/Way) in your classroom. OpenStreetMap nodes and ways are both described by [tags](https://wiki.openstreetmap.org/wiki/Tags), which vary greatly across regions in terms of availability, completeness, and reliability. The tags that are listed are the tags that are available from the data that you retrieved and may vary from what is shown in the example below.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/884d359e-11ef-4abc-befa-595e4596f84c)

Once you have selected a tag, a preview of the default texture will be shown to the right. Some tags are very commonly used and therefore have a default texture, such as the tree shown above. Other tags may be less common and not have a texture, so a default texture is used to show them. You can click on the image preview to expand a complete list of available textures and change it to any node that is registered in the game. 

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/2aad4d88-642e-4ce0-af71-86351b243d56)

In addition to selecting the node texture that you want to use for a given tag value, you can also extrude the texture (repeat the texture vertically) to some height above the ground. A height above ground of 0 will place the node at ground level. A height above ground of 5 will place the node texture at heights 0, 1, 2, 3, 4, and 5 above the ground. 

[To top of page ↑](#Navigation)

# Map

## What is the map?

The map extends the plain vanilla Minetest minimap with features that directly integrate with Minetest Classroom to allow players to take spatial notes and share spatial locations within classrooms.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/a73974b4-89eb-4056-8a30-2902a757ff99)

## Take spatial notes

Record a note for yourself in a classroom. Once recorded, you can teleport there, share it in the global chat, or even place a temporary marker in the game that other players can see.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/52273c27-e8e3-453b-bf61-587e065d89ff)

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/2295ae79-9f04-49cc-80fa-bbd8a71c88f0)

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/dfa78689-d0a5-4fe4-bc28-6613867c4c4c)

[To top of page ↑](#Navigation)

## Navigate digital twins

If a classroom is created with a digital twin method like openstreetmap or using LiDAR, then the metadata for the classroom includes a reference coordinate that is used to display real-world coordinates for the classroom in real-time as the player moves around. The options for the types of coordinates to display are given by the buttons below the map. Classrooms can also have metadata to reference elevation, which can also be displayed. The coordinates and/or elevation will be displayed in the bottom-left corner of the player's screen and the coordinates will change as the player moves around the classroom.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/1249905b-7808-43e1-b1f4-f465169daea0)

### UTM

`UTM` will display coordinates in Universal Transverse Mercator. These coordinates are in units of meters and represent position on a 2D map projected in UTM using the local UTM zone where the digital twin is located.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/62046852-30fd-49f3-a40a-03df6d17837a)

[To top of page ↑](#Navigation)

### Lat/Lon

`Lat/Lon` will display coordinates in decimal degree format for latitude and longitude. These coordinates are in angular units (degrees) and represent position on the 3D Earth.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/d4ad6e3b-a196-4d65-8353-80fa4af3d5ac)

[To top of page ↑](#Navigation)

### Local

`Local` will display local 3D cartesian coordinates that are relative to the origin of the classroom `{x=0, y=0, z=0}`.

![image](https://github.com/ubc-minetest-classroom/minetest_classroom/assets/61996662/3bf7d3c2-1d90-46ef-94a1-3e5d462d7125)

[To top of page ↑](#Navigation)

### Off

`Off` will turn off the display of coordinates.

[To top of page ↑](#Navigation)

# Players

# Moderation

# Reports

# Help

# Server