In vanilla, all chunks act as data storage for world objects. If a chunk's data is deleted the world doesn't know what's supposed to be there and will reset the chunk.

Similarly, we may sometimes only want to load and save data when a chunk is loaded. VLK provides a system that replicates this minecraft feature:
PluginWorldData, PluginChunkData and IChunkDataHandler

# PluginWorldData
This class handles world data saving for a specific world, it contains a map of PluginChunkData that can be used to access data chunks. When a chunk loads, the chunk data for said chunk will be created and added to the world data, if there is data to load it will also be loaded. On unload, the PluginChunkData will save and be removed from the PluginWorldData object.

## Methods:
### static PluginWorldData getWorldData(World OR WorldUUID) 
Returns the plugin world data for a bukkit world.
### static PluginChunkData getChunkData(World, Location OR ChunkPos)
Returns the plugin chunk data for a bukkit world at the chunkpos/location.
### static getChunkDataHandler(World, Chunkpos, Class<T extends IChunkDataHandler>)
Returns the IChunkDataHandler for the provided class
### getChunkData(ChunkPos p)