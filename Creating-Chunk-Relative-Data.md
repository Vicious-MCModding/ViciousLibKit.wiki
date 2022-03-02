In vanilla, all chunks act as data storage for world objects. If a chunk's data is deleted the world doesn't know what's supposed to be there and will reset the chunk.

Similarly, we may sometimes only want to load and save data when a chunk is loaded. VLK provides a system that replicates this minecraft feature:
PluginWorldData, PluginChunkData and IChunkDataHandler

# PluginWorldData
This class handles world data saving for a specific world, it contains a map of PluginChunkData that can be used to access data chunks. When a chunk loads, the chunk data for said chunk will be created and added to the world data, if there is data to load it will also be loaded. On unload, the PluginChunkData will save and be removed from the PluginWorldData object.

## Methods:
### static 
* PluginWorldData getWorldData(World OR WorldUUID) 
- Returns the plugin world data for a bukkit world.
* PluginChunkData getChunkData(World, Location OR ChunkPos)
- Returns the plugin chunk data for a bukkit world at the chunkpos/location.
* getChunkDataHandler(World, Chunkpos, Class<T extends IChunkDataHandler>)
- Returns the IChunkDataHandler for the provided class
### instance
getChunkData(ChunkPos p) returns the chunk data at the pos.

# PluginChunkData
Handles chunk data saving. It contains a map of IChunkDataHandlers that can be used to access specific data types. When the chunk loads, a data handler of each type will be generated if necessary and all data will be loaded into its respective handler. You need to get an instance of this object from PluginWorldData.
## Methods:
### static
* void registerDataType(Class<?>, Supplier<IChunkDataHandler>)
- Registers an IChunkDataHandler.
### instance
* IChunkDataHandler getDataHandler(Class<?>)
- Gets the chunk's data handler for the supplied class. Throws a DataTypeNotFoundException if no datatype is registered for the class.
* IChunkDataHandler getDataHandlerExceptionless(Class<?>)
- Does the same as above but exception handling is handled in the method already. Should be used if you know the data handler will always be registered.

# IChunkDataHandler
Handles ChunkData management for a specific datatype. How you implement this system is very open ended so I can't really give you much help here.
See data.provided.multiblock.MultiBlockChunkDataHandler for a good example.

## Methods:
* handleBlockChange(Block)
Called when a block changes in the chunk
* handleBlockChange(BlockInstance bi, Block b)
Called when a block is broken in the chunk. The BlockInstance object contains an AIR instance representing the final result of the block change operation.
## Do I actually need to save anything?
No. In fact VLK has a ChunkDataHandler that does not save data. The InventoryWrapperChunkDataHandler is a good example of this.
## Good practices
Use a DataID that is plugin specific such as "mypluginmydataid". Conflicting data ids will cause problems.
VLK already uses the following IDs: "multiblock", "netnode". Shut up I don't have to follow my own rules what are you talking about.

If your datatype doesn't save immediately when edited, call #save when in your #unload method. Chunkdata is not saved by default when a chunk unloads.

Take advantage of handleBlockChange! It will be called whenever a block changes in the chunk and can significantly improve performance if used properly (again see the MultiBlockChunkDataHandler)