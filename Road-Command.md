# Introduction
This page will explain how you can generate roads using the Road Generator.<br>

The Road Generator is designed to generate roads on the ground using a series of WorldEdit curve commands of varying radii. You can include various parameters with the command, for example, the number of lanes, road material, sidewalk material, and the size and gap of road lines. You do not need to fill all parameters, although the more parameters you include with the command, the closer the result will fit your requirements. If you don't know a parameter, just leave it out, and the system will select a value for you.<br>

The road generator generates roads by replacing the ground around a series of selected convex points with //curve. Therefore, it works best if you choose your WorldEdit selection carefully in relation to the terrain.

# Using the command

To generate a road, follow these steps:

1. Type `//wand` to get a WorldEdit wand, which we will use for selecting our points. Alternatively, you can use `//farwand` which will turn your currently held item into a wand which can be used from long distances.
2. Do `//sel convex` to enter the convex selection mode.
3. Select the starting point of your road by left clicking on the ground where you would like your road to start.
4. Right click at points along the middle of the road you would like to generate. Please note that you currently need to select a minimum of 3 total points in order for the road to generate. 
5. Run the generator command, `/gen road <paramaters>`. Alternatively, you can enter the generator GUI with `/gen`.

# Parameters

To customize road generation, you may add parameters.<br>
All parameters are **optional** and if not set they will use a pre-determined fixed value.

## Size Parameters

![Road Size Parameters]()

### Floor Count [-fc]

The Floor Count Parameter defines the numbers of floors of the building.
To change the floor count, add the `-fc` flag:
```
/gen house -fc <amount>
```

### Floor Height [-fh]

The Floor Height Parameter defines the height of each floor of the building.
To change the floor height of the building, add the `-fh` flag:
```
/gen house -fh <height>
```
**Default:** 3

### Base Height [-bh]

The Base Height Parameter defines the height of the base at the bottom of the building.
To change the height of the base of the building, add the `-bh` flag:
```
/gen house -bh <height>
```
**Default:** 1

### Window Height [-wdh]

The Window Height Parameter defines the height of the windows of the building.
To change the window height of the building, add the `-wdh` flag:
```
/gen house -wdh <height>
```
**Default:** 2

### Window Width [-wdw]

The Window Width Parameter defines the width of the windows of the building.
To change the window width of the building, add the `-wdw` flag:
```
/gen house -wdw <width>
```
**Default:** 2

### Window Distance [-wdd]

The Window Distance Parameter defines the spacing between the windows of the building.
To change the window distance of the building, add the `-wdd` flag:
```
/gen house -wdd <distance>
```
**Default:** 2

### Max Roof Height [-mrh]

The Max Roof Height Parameter defines the maximum height of the roof of the building.
This can be useful for large buildings with a gable roof that should not extend a certain height.
To change the maximum roof height of the building, add the `-mrh` flag:
```
/gen house -mrh <distance>
```
**Default:** 10
## Block Parameters

### Wall Block [-w]

The Wall Block defines the main color of the facade of the building.
To change the building's wall material, add the `-w` flag:
```
/gen house -w <id>
```
**Default:** A random wall block <br>
To find the correct ID of the block you want to use, click [here](https://www.digminecraft.com/lists/item_id_list_pc_1_12.php)


### Roof Block [-r]

The Roof Block of the building. Please note that some roof types will have a limited block selection. <br>
For the `FLAT` roof type use full blocks.<br>
For the `SLABS` roof type use slabs.<br>
For the `STAIRS` roof type use stairs.<br>
To change the building's roof material, add the `-r` flag:
```
/gen house -r <id>
```
**Default:** A random roof block depending on the selected roof type<br>
To find the correct ID of the block you want to use, click [here](https://www.digminecraft.com/lists/item_id_list_pc_1_12.php)

### Base Block [-b]

The Base Block defines the base at the bottom of the building.
To change the base color of the building, add the `-b` flag:
```
/gen house -b <id>
```
**Default:** A random base block <br>
To find the correct ID of the block you want to use, click [here](https://www.digminecraft.com/lists/item_id_list_pc_1_12.php)

### Window Block [-wd]

The Window Block defines the block that is used for the windows of the building.
To change the Window color of the building, add the `-wd` flag:
```
/gen house -wd <id>
```
**Default:** 95:15 (*minecraft:black_stained_glass*) <br>
To find the correct ID of the block you want to use, click [here](https://www.digminecraft.com/lists/item_id_list_pc_1_12.php)
<br>
<br>





## Other Parameters

### Roof Type [-rt]

To change the roof type of the building, add the -rt flag:
```
/gen house -rt <type>
```
**Default:** A random roof type <br>

**Roof Types**:
- FLAT - A flat roof surrounded with carpet 
- SLABS - A flat gable roof made out of slabs
- STAIRS - A gable roof made out of stairs