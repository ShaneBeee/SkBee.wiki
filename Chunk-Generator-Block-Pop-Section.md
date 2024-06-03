In this section, we can decorate our chunk.        
This section is called once per chunk.         
This step is the last step in chunk generation. When this is called, blocks/biomes have been determined.

# EXPRESSIONS:
Let's talk about some of the available expressions we have that work in this section.
### ChunkData Biome:
```vb
chunk[ ]data biome
```
This expression is used to tell the generator which biome you will be using.

### ChunkData Block:
```vb
chunk[ ]data block[data] at %vector% 
```
Represents BlockData of blocks in a ChunkData.      
This can be used to get/set BlockData when decorating your chunk (ex: trees, bushes).  

# EXAMPLE:
In this simple example, we're randomly placing a structure in the chunk.   
(The structure is loaded earlier in an on load event)     
```applescript
block pop:
	chance of 25%:
		# To determine our x/z coorddinates we first multiple the chunk data chunk x/z by 16 (this gives us world position)
		# Then we add a random integer to offset
		set {_x} to (chunk data chunk x * 16) + (random integer between 0 and 15)
		set {_z} to (chunk data chunk z * 16) + (random integer between 0 and 15)
		# This expression is a custom expression used to get our block noise (previously used in our chunk generator)
		# This will help us determine the highest block location at this position
		set {_y} to block noise at {_x}, {_z}
		# We can now place a structure at this location
		place chunkdata structure {-structure::stone_blob} at vector({_x}, {_y}, {_z})
```
