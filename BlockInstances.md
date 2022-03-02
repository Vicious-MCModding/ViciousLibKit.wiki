Block Instances are a simple way of representing a non-existent block in the code.
They aren't meant to be used to create blocks, rather for structure validation and block matching.

You can make block instances in two ways:
1. By passing in a Block object:
```java
new BlockInstance(Block b);
```
2. By doing it yourself:
```java
new BlockInstance(Material.STONE);
```

Doing things yourself can be more challenging as it requires you to understand how BlockData works. For example, Pillars contain a BlockData type known as Orientable which allows them to be orientated relative to an axis. However, Stairs do not contain Orientable BlockData and instead use Bisected and Directional. This is important to understand because BlockInstance methods such as .facing and .orientation are meant to be used only for blocks with specific data types. Using .facing() on a pillar will create a BlockInstance with a pillar material BUT with a Data type that pillars can never have. Thus doing something like what I have below is nonsensical and won't work properly.
```java
BlockInstance bi = new BlockInstance(Material.PURPUR_PILLAR).facing(BlockFace.NORTH);
System.out.println(bi.matches(An actual pillar block)) <- prints false always because the incorrect data type was used.
```

Now that that's out of the way, here's a detailed list of all block properties BlockInstance supports.

### Directionals
.facing(BlockFace)

### Bisected
.vOrientation(Axis)

### Waterlogged
.waterLogged(boolean)

### Slab
.slabType(Slab.Type)

### Orientable
.orientation(Axis)

# Other Provided Classes
## BlockInstanceMultiple
Use to allow a list of block instances to be matched
## BlockInstanceSolid
Matches any block that is solid (not liquid or air).
## BlockInstanceMaterialOnly
Matches any block matching the provided material.
## Creating your own
Create a child class off of Block Instance and override whatever methods necessary.