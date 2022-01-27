## What they are
Simply put BlockTemplates store BlockInstances in a 3 dimensional array list. You can use them to store blockstates for later.

Here's how to create one.
Imagine we have this stone circle we want to represent as a BlockTemplate.
![](https://i.imgur.com/H5lHsxU.png)
Creating one with this is very simple. Here's exactly how

```java
BlockInstance s = new BlockInstance(Material.STONE);
BlockTemplate ex = BlockTemplate.start().x(s,s,s).z()
                                        .x(s,BlockInstance.AIR,s).z()
                                        .x(s,s,s).finish(1,0,1);
```

This creates our template. DO NOTE THOUGH!!! TEMPLATES START FROM THE NORTH-WESTERN CORNER!
This means that in our template above, relative to this page, Up is North, Right is East, Down is South, and Left is West.
But what does .x() and .z() really do?

.x(BlockInstance...) adds blocks to the template. For every block added, the x index increases by 1. So in this instance ```.x(s,s,s)```
The first s is at index 0, the second index 1, the third index 2.

.z() increments the z index and resets the x index to 0. This means that in ```.x(s,BlockInstance.AIR,s)``` BlockInstance.AIR is at x index 1.

.finish(x,y,z) indicates the position where the structure is meant to be formed relative to. Indicating this is necessary for the template to be correctly orientated.

That's pretty simple to understand but things get a lot more difficult to wrap your head around with larger and more complex structures such as this one.

![](https://i.imgur.com/GwKiOYo.png)
The code representing this structure is about 100 lines long. Unfortunately we don't yet have a way to create BlockTemplates using in world selections (yet).
It also contains stairs, slabs, pillars, and end rods. All of these have special block data that needs to be accounted for. See this [page](https://github.com/Vicious-MCModding/ViciousLibKit/wiki/BlockInstances) for info on how to create BlockInstances representing more complex blocks.

For now I'll go over methods this system includes.

.y() Increments the y index and resets x and z, Structures are created bottom up so y = 0 is the bottom layer and y = 0+1+... is the top.

.x(Integer,BlockInstance) Adds Integer number of BlockInstance to the current z row.

.air(Integer) Adds Integer number of BlockInstance.air to the current z row.

.any(Integer) Adds Integer number of null to the current z row. In Multiblock structures, null instances count as wildcard blocks and can be any block.

.copyY(Integer) copies the entire XZ plane to the next plane.

.get(x,y,z) Gets the block at the provided coordinate. Returns null if the index is out of bounds. This coordinate must be normalized to the North-West-Bottom corner of the template.

.rotate(BlockFace) copies and rotates the template to face the correct direction ASSUMING THE TEMPLATE IS CURRENTLY FACING NORTH!!!

.rotate90Clockwise() copies and rotates the template 90 degrees clockwise.

.rotate90CounterClockwise() copies and rotates the template 90 degrees counter clockwise.

.rotate180() copies and rotates the template 180 degrees.

.flipX() copies and flips the blocks on the x axis.

.toString() returns a string of the current orientation

.allOrientations() returns a string of all 8 possible orientations: NORTH,NORTH-FLIPPED,SOUTH...


.finish(x,y,z) Sets the position of the template's "start position". The value of this should be the coordinates of the block you want the template to be created relative to. Providing values of 6,1,6 will select the block instance at (6,1,6). In multiblocks, when MultiBlockHandler#create is called, the block template will be orientated on (6,1,6) relative to the block in the actual game. Providing this value is necessary for the multiblock system to properly validate a multiblock's existence using math. So if you have come here from the multiblocks section, If you have a multiblock such as: 

X X X X X And you want your template orientated around P  
X X X P X call finish(3,0,1)

### Debugging templates
The best way is to call template.toString() This will print all layers bottom up. The startpos will be indicated with a "}" All block instances will be indicated by their material type's first character.
template.allOrientations is also a good option as it will print every orientation of your structure.