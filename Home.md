Welcome to the cityGen wiki!

This will explain how to use the script to generate your own road layout

### Workflow

### Command map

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

```/c 

