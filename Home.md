Welcome to the cityGen wiki!

This will explain how to use the script to generate your own road layout

# Workflow

This explains the expected workflow, more details about individual commands are further ahead

Since the area clear command will yeet all the blocks withing the area from -63 to to 320 it is recommended to work in a new superflat world within a perimeter or within a void world

1. The very first step is initializing the build area with the ```/c area <sizeX> <sizeZ>``` command

2. Then the tensor field should be edited by adding basis fields with the ```/c field``` command tree

3. Next, road types should be added with the ```/c roads``` command tree

4. At this point you can generate the road streamlines and see how they turn out

5. Once you are happy with the streamlines (or any time between adding road types and placing them in the world) the road assets should be edited. (see ```/c assets roads```)

To ensure that the roads end up looking as you expect, make sure to read the asset building instruction section

7. Now you can place the roads along the streamlines with ```/c roads placeAll``` or ```/c roads <level>``` commands

# Command map

The main command to use this script is /c, under that there are 6 main subcommands
* area
* restore
* save
* field
* roads
* assets

## Restore
This command loads a save file.
By default it loads save file named default, but 
```/c restore <name>```
loads a city with a custom name.
Starting the script also automatically loads the default city.
Save files are located in the folder cities.

## Save
This command saves the current configuration of the city to a file.
By default the file is named default, but
```/c save <name>```
saves a city with a custom name.
Custom naming is not properly implamented yet and making any changes in the city configuration auto saves it to the default city

## Area
This command is used to initialize the area and change some settings

```/c area <sizeX> <sizeZ>```

This initializes a build area with origin at player location and default y level at player y level.

<sizeX> and <sizeZ> sets the size of the build area in positive X and Z directions.

Currently this is the only way to initialize an area and there is no way to move it or change the dimensions, only default y level can be changed

```/c area clear```

This yeets all the blocks from y-63 to y320 within the area and does it with a single //replace so be careful 

The workings of this command are a subject to change

```/c area display```

This toggles displaying the tensor field

```/c area display <step>```

This changes the tesnor field display density (bigger = less dense)

```/c area defaultY <defaultY>```

This changes the default Y level to the specified y level, currently all the roads are generated and placed at the default y level

## Field

This allows adding and editing basis fields that control how the tensor field behaves

```/c field```

This is supposed to display some info about the selected basis field but it dosn't do that

```/c field radial <size> <decay>```

This adds a radial basis field at the player position with the specified size and decay 

Size sets the radius of the basis field influence area

Decay sets how strongly the field influences the grid, reccommended values are between 1 and 50, 1 being the strongest

Example:

![image](https://user-images.githubusercontent.com/55497525/185736933-4dca8fd8-36ce-4dc7-811a-e35ff4ec83a6.png)

```/c field grid <size> <decay> <angle>```

This adds a grid basis field at the player position with the specified size and decay and angle

Size sets the radius of the basis field influence area

Decay sets how strongly the field influences the grid, reccommended values are between 1 and 50, 1 being the strongest

Angle sets the tensor rotation angle within the fields influence area

Example (45 degree angle):

![image](https://user-images.githubusercontent.com/55497525/185737026-86dd8b76-3254-4272-aba0-3979158e256b.png)

```/c field selection <mode>```

This sets the selection mode for editing basis fields, there are 2 selection modes:
* closest
* lookingAt

Mode closest selects the field closest to the player

Mode lookingAt selects field closest to the player cursor interstect point with the default y plane (if there is no intersect point closest basis field to the player is seleced instead)

```/c field move```

This moves the currently selected basis field to the player location

```/c field set <variable> <value>```

This changes the selected field control values

Variable argument sets which variable to change and the value is what the new value should be

```/c field remove```

This removes the selected basis field

```/c field set recommended```

This adds the recommended basis fields (atm it doesn't remove existing basis fields)

## Roads

This deals with adding, and editing road types, and generating, and placing generated roads

```/c roads <level>```

This displays info about the specified road level

```/c roads <level> <dsep> <dtest>```

This adds a road level or initializes a new road at the specified level (should be changed to just editing the parameters if the road already exists)

level specifies where in the road heirarchy the road sits, 0 being the main roads, higher level numbers should be used for smaller roads

skipping levels will create multiple sets of roads that ignore each other

dsep sets the min seperation between roads, smaller = more roads and closer together

dtest, i'm not _really_ sure how this works, but i know it gets ignored if it's bigger than dsep

```/c roads <level> generate```
```/c roads generate```

these 2 commands either generate the specified road level or all roads

generating a lower level road will automatically generate all the roads above it (0 being the highest level)

this will only generate the streamlines and display them, the roads will not be actually built into the world

If the specified road level already has generated streamlines it will clear them and generate new

Generating all streamlines will clear all existing streamlines

```/c roads <level> place```
```/c roads placeAll```

This either places the specified road level or them all

if a road is generated before placing, the generated streamlines will be used, otherwise they will be generated before placing

```/c roads <level> clear```
```/c roads clearAll```

This clears the generated streamlines of the specified road level or them all

```/c roads <level> color <r> <g> <b>```

This will change the road streamline display color at that level to the specified rgb value

```/c roads recommended```

This initializes levels 0, 1, 2 with recommended values (values subject to change after actual city building with this script)

```/c roads yeetPlaceholder``` 

This replaces all the placeholder blocks within the area with air in a single //replace command

Currently the global placeholder block is green_stained_glass, and the only way to change it is by changing the code (subject to change)

## Assets

This command deals with asset building

```/c assets roads <level> load```
```/c assets roads load```

This creates asset editors for the specified road level or all levels at the player location

When creating the asset editors for all roads they are offset in the positive z axis from the player location by 2*level value

```/c assets roads <level> <width> <height>```
```/c assets roads <width> <height>```

This chnages the asset creator size either for all roads or the specified road level

```/c assets roads <level> save```
```/c assets roads save```

This saves the blocks present in the asset builders for all of them or only for the specified level

```/c assets roads <level> clearProtectedBlocks```
```/c assets roads clearProtectedBlocks```

```/c assets roads <level> addProtectedBlock <block>```
```/c assets roads addProtectedBlock <block>```

```/c assets roads <level> removeProtectedBlock <block>```
```/c assets roads removeProtectedBlock <block>```

These commands are used to edit either the global protected block list or the individual protected block lists for the levels

Changing the global protected block list will reset all individual protected block lists to the global protected block list


# Asset building instructions

This section will explain how to build the road assets to make the roads look as expected

This is how road asset builders look

![image](https://user-images.githubusercontent.com/55497525/185739870-c4fabf41-850d-4f05-bfc2-efd07d204dd4.png)

This is a road builder with some additional markings to explain how it works

![image](https://user-images.githubusercontent.com/55497525/185740002-0dcc403d-cfd4-4d03-b624-7d3d3d91b5bf.png)

The arrow is towards positive x direction, and the blocks further along it will be placed further from the road streamline in both directions

Road placing works by taking a single steamline section and placing blocks perpendicularly to the direction of the section which is a short line

That means that the block numbered 0 will be the centre block and the block numbered 7 will be the edge block on both sides of the road

Blocks in higher layers will have the same x and z coordinates as the lower layer blocks

Above the road blocks, placeholder blocks should be used (green_stained_glass by default, currently no way to change it without changing actualy code) 

Placeholder blocks along with the protected block list (that can be edited globally or individually for each road level) ensure that the intersections are generated properly

If a block is in a protected list then all the setblock commands for that block will have a replace tag, otherwise they will have a keep tag.
This means that when a new road goes through an existing road it will only replace blocks that are not in the protected block list

So the protected block list should contain all blocks the road itself is made out of and the placeholder blocks, but should not include sidewalk blocks

A road layout generated over a 300 x 300 block area with the reccomended basis field placement and recomended road parameters and the assets as shown above (extra blocks around edges is what's left from the previous generated layout, they are there because they are outside the build area)

![image](https://user-images.githubusercontent.com/55497525/185741073-88066bc6-7c6f-4cb0-b7bb-8ff37052a759.png)


