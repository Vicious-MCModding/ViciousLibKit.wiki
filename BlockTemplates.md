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
                                        .x(s,s,s);
```
This creates our template. DO NOTE THOUGH!!! TEMPLATES START FROM THE NORTH-WESTERN CORNER!
This means that in our template above, relative to this page, Up is North, Right is East, Down is South, and Left is West.
But what does .x() and .z() really do?
.x(BlockInstance...) adds blocks to the template. For every block added, the x index increases by 1. So in this instance ```.x(s,s,s)```
The first s is at index 0, the second index 1, the third index 2.
.z() increments the z index and resets the x index to 0. This means that in ```.x(s,BlockInstance.AIR,s)``` BlockInstance.AIR is at x index 1.

That's pretty simple to understand but things get a lot more difficult to wrap your head around with larger and more complex structures such as this one.

![](https://i.imgur.com/GwKiOYo.png)