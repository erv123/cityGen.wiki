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

