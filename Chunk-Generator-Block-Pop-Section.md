In this section, we can decorate our chunk.        
This section is called once per chunk.         
This step is the last step in chunk generation. When this is called, blocks/biomes have been determined.

# EXPRESSIONS:
Let's talk about some of the available expressions we have that work in this section.
### ChunkData Biome:
```vb
chunk[ ]data biome at %vector%
```
This expression is used to determine which biome is located at a specific position.       
You can use this to determine which blocks/structures to place based on biomes.   
NOTE: The vector represents a chunk position, not a world position.       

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
		# We start off by getting the x/z of a random block in the chunk
		set {_x} to (random integer between 0 and 15)
		set {_z} to (random integer between 0 and 15)

		# This expression is a custom expression used to get our block noise (previously used in our chunk generator)
		# This will help us determine the highest block location at this position
		set {_y} to (block noise at ((chunk data chunk x * 16) + {_x}), ((chunk data chunk z * 16) + {_z})) + 1

		# We can now use this data to get the biome of the block where we want to place a structure
		set {_biome} to chunk data biome at vector({_x}, {_y}, {_z})

		# Now we need to get the world position of this block
		set {_x} to (chunk data chunk x * 16) + {_x}
		set {_z} to (chunk data chunk z * 16) + {_z}
		
		# We can now place a structure at this location
		# We can change the structure based on which biome we have here
		if {_biome} != desert:
			place chunkdata structure {-structure::stone_blob} at vector({_x}, {_y}, {_z})
		else:
			place chunkdata structure {-structure::palm_tree} at vector({_x}, {_y}, {_z})
```
