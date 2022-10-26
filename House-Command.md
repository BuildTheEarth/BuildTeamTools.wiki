# Introduction
This page will explain how you can generate building shells using the House Generator.<br>

The House Generator is designed to generate a basic shell of a building which can later be improved and detailed by hand. You can include various parameters with the command, for example, the building's height, wall material, window size and roof type. You do not need to fill all parameters, although the more parameters you include with the command, the closer the result will fit your requirements. If you don't know a parameter, just leave it out, and the system will select a value for you.<br>

The house generator works by using a brick outline of the building on the ground. You may choose to use the building outlines generated during world generation, or alternatively you may create your own building outlines.

# Preparation

Before generating the building, please follow these steps to ensure that the house generates without any issues:

1. If the building's outline is not made out of <img src="https://www.digminecraft.com/block_recipes/images/bricks.png" width="16" height="16"> Brick Blocks (ID: 45) make sure to change it to this block.
2. Make sure that the entire outline is at the same height/level.
3. Place a <img src="https://www.digminecraft.com/block_recipes/images/yellow_wool.png" width="16" height="16"> Yellow Wool Block (ID: 35:4) in the center of the outline.
4. Create a selection with WorldEdit that includes the entire outline using a polygon selection (`//sel poly`).

If you did everything correct, your selection should now look similar to this:
<br>
<br>
<img src="https://user-images.githubusercontent.com/66020920/197909354-b86c5b53-d53e-4c5b-a0bc-5ade25d15ed2.png" width="500px">
<br>
<br>
<br>
<br>

To enter the generator GUI, enter:

```
/gen
```
Then, select the `Generate House` option. The following pages will then allow you to set each of the parameters for your house


Alternatively, to generate a simple random house, enter:

```
/gen house
```

If you made a mistake you can undo the generation with:

```
/gen undo
```



# Parameters

To customize building generation, you may add parameters.<br>
All parameters are **optional** and if not set they will either use a random or fixed value.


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


## Size Parameters

![Building Height Parameters](https://user-images.githubusercontent.com/66020920/167269529-da44ce09-e2a4-4b02-819f-5a36ac7f1303.png)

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