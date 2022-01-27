Multiblocks use the JSONTrackable feature of ViciousLib to store themselves and are designed to be as optimal as possible.

Multiblocks are persistent (meaning they will continue to exist even after server restarts) and have the following properties:
- A bounding box which will be checked every time a block update occurs within a chunk it is a part of (Pretty much instantaneous calculation, low server CPU strain)
- A file which contains saved data, You can even save extra data to this file if need be! Example to come!
- A UUID to differentiate it from other blocks.
- A Class type representing what type of multiblock it is.
- A BlockTemplate which is used to validate if the structure is correct.
## Creating a multiblock
### Create a multiblock class
```java
class ExampleMultiBlock extends MultiBlockInstance{

}
```
### Create a BlockTemplate
```java
BlockTemplate exampleTemplate = BlockTemplate.start().x(Bl...
```
Whoa hold up what's a BlockTemplate? Glad you asked!
A block template is simply what you expect your multiblock structure to look like. See this [page](https://github.com/Vicious-MCModding/ViciousLibKit/wiki/BlockTemplates) for how to create one.

## Persistence Mechanics
Multiblocks will always be saved to the chunk when created and will only be loaded when the chunk loads. Multiblocks can only be destroyed in a few ways...
1. Placing a block in a structure that requires open space.
2. Destroying a block in the structure.
3. Deleting the Multiblock save file.