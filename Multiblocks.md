# Warning! This will be changed drastically in this next plugin update!
Multiblocks use the JSONTrackable feature of ViciousLib to store themselves and are designed to be as optimal as possible.

Multiblocks are persistent (meaning they will continue to exist even after server restarts) and have the following properties:
- A bounding box which will be checked every time a block update occurs within a chunk it is a part of (Pretty much instantaneous calculation, low server CPU strain)
- A file which contains saved data, You can even save extra data to this file if need be!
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

## Registration
Call MultiBlockService.registerMultiblock(yourMultiBlockInstanceClass,multiblockID,constructorFunction,reconstructorfunction);
What all of this is for:
* The ID is a string that should be unique. For good practice, include your plugin's name in the multiblock id to ensure it is unique.
* The constructor and reconstructor functions are created by calling YourMultiBlockInstanceClass::new. You'll need to override BOTH constructors. The constructor creates the multiblock, the reconstructor instantiates the multiblock when it is loaded from chunk data.

## Persistence Mechanics
Multiblocks will always be saved to the chunk when created and will only be loaded when the chunk loads. Multiblocks can only be destroyed in a few ways...
1. Placing a block in a structure that requires open space.
2. Destroying a block in the structure.
3. Deleting the Multiblock save file.

### Adding persistent data
You can add persistent data to a multiblock by calling add(TrackableValue) in your multiblock class
```java
class ExampleMultiBlock extends MultiBlockInstance{
  public TrackableObject<String> name = add(new TrackableObject<>("name",()->"jerry",this));
}
```
These need to be added either via the constructor or during the initialization of the object such as above.
Now, when your multiblock's name is changed it will be updated in the save file. When your multiblock is loaded from save data, it will have the name you gave it.

This is good and all but there are limits to this system. Not every Object type is supported yet. You can see valid objects by viewing jsonParsers in TrackableObject.class.

If you want to store an Enum value, use TrackableEnum instead.

## Adding multiblocks to the World

By default, registering your multiblock does not make VLK instantiate it automatically. To make VLK search for your multiblock, you need to call MultiBlockHandler.registerClickListener(Material,MultiBlockInstanceClass).
Doing this will make VLK check for your structure when a block is "place clicked" with a stick and will inform players if there is something wrong with the structure.

You can also create your own system for this. You can call PluginWorldData#createMultiBlock to instantiate a multiblock instance at a location.