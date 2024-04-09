Time to generate a chunk.    
This section is called once per chunk.

# EXPRESSIONS:
Let's look at some available expression you can use in this section.     
## ChunkData Biome:
```vb
chunk[ ]data biome at %vector%
```
This expression is used to get a biome at a specific point in the chunk.    
You may want this to decide which block to place.     
The vector represents a position in the chunk not a position in the world. (ie: x/z values are from 0-15)

## ChunkData Block:
```vb
chunk[ ]data block[data] at %vector%
```
This expression is used to set a block in a chunk during generation.    
Same as the biome expression, the vector represents a position in the chunk not in the world.

## ChunkData Blocks:
```vb
chunk[ ]data block[data]s (between|within) %vector% (and|to) %vector%
```
Similar to the ChunkData Block expression, this can be used to quickly fill a bunch of blocks at once.  
Same as the above expression, the vector represents a position in the chunk not in the world.    

## ChunkData Chunk X/Z:
```vb
chunk[ ]data chunk (:x|z)
```
This expression is used to the get X/Z coordinations of a chunk.    
You can multiply this number by 16 to help get where in the world a block is located.
This can be used to help with noise generation.     

# EXAMPLES:
## Simple Example:
