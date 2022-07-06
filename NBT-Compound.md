NBT Compounds are the base of how NBT works in SkBee. Let's break down the different ways to get an NBT compound.

# Getting Values

So now that you know what NBT looks like and a bit of how it works, now it's time to get into getting the values of a key (aka tag) and entire compounds of things, which is actually very simple to do.

## Getting The Compound of Something

Commonly when dealing with NBT compounds, you will want to get the compound of something to then manipulate it later on, luckily thats very easy to do with the `nbt compound` expression.

The expression allows you to get the compound of many things, including entities, blocks, items, chunks, files and strings.

## Strings
The basic way to create a new NBT compound is from a string.   
```
nbt compound of %string%
```
EX:
```vb
set {_n} to nbt compound from "{someNBT:1}"
```
This will create a simple new NBT compound, which can be manipulated however you want, or merged with another compound (ie: an entity, or item)    
To create an empty compound, here is what you'd do:
```vb
set {_n} to nbt compound from "{}"
```
With this, you can manipulate it however you want. 

## ItemStacks
There are a couple different methods for getting NBT compounds for items. 
Let's look at the syntaxes, then look and what they do.

```
nbt compound of %itemtype%
nbt item compound of %itemtype%
```

### NBT Compound
The first option here will return the FULL NBT of an ItemStack.    
This includes "id" (which item it is), "Count" (how many in the stack) and "tag" (this is where MC stores all info on an item stack).   
**NOTE**: When getting NBT for an ItemStack this way, it will be a copy of the NBT. This means any changes will not apply directly to the ItemStack, you will have to create a new item from this compound (luckily we have an expression for that).   
 
Here is an example of what the FULL NBT of a diamond sword enchanted with sharpness looks like.
```
{id: "minecraft:diamond_sword", Count: 1b, tag: {Enchantments: [{id: "minecraft:sharpness", lvl: 5s}], Damage: 0}}
```

### NBT Item Compound
The second option will return everything that is within the "tag" compound of an ItemStack.   
**NOTE**: When getting NBT for an ItemStack this way, any changes you make to this compound will directly apply to the ItemStack.

Here is an example of what the item NBT of a diamond sword enchanted with sharpness looks like.
```
{Enchantments: [{id: "minecraft:sharpness", lvl: 5s}], Damage: 0}
```

### Custom Item NBT
Anytime you want to add custom NBT to an item, it will need to be within the "tag" tag.    
If you are using `nbt item compound` just plop your custom NBT anywhere. But if you are using the `nbt compound` expression, make sure to store all custom data within the "tag" tag.

## Entities
You can easily get the NBT compound from an entity
```
nbt compound of %entity%
```
EX:
```vb
set {_nbt} to nbt compound of event-entity
```
Any changes you apply to this compound, will automatically update the entity.    

### Custom Entity NBT
Minecraft does not natively support custom NBT on entities.    
Luckily SkBee has a hacky method to allow this.   
All custom NBT on an entity will need to be store within the "custom" tag.

## Blocks
You can easily get the NBT compound from a block.
```
nbt compound of %block%
```
EX:
```vb
set {_n} to nbt compound of target block of player
```
Any changes you apply to this compound, will automatically update the entity.    

### Custom Block NBT
Minecraft does not natively support custom NBT on blocks.    
Luckily SkBee has a hacky method to allow this.   
All custom NBT on a block will need to be store within the "custom" tag.

## Chunks
You can easily get the NBT compound of a chunk.
```
nbt compound of %chunk%
```
EX:
```vb
set {_nbt} to nbt compound of chunk at player
```
This allows you to store whatever data you want in a specific chunk.   
Chunk must be loaded for this to work.   

## Files
You can easily grab the NBT compound of a file
```
nbt compound of file %string%
```
EX:
```vb
set {_n} to nbt compound of file "world/playerdata/someuuid.dat"
```
This example would return the NBT compound of an offline player.   
If the file isn't found, SkBee will create a new file for you.   
This can be great alternative for saving information to files.   
Files can end with ".dat" or ".nbt" (other formats.... I dunno what'll happen).    
When manipulating file NBT, changes will not be automatically applied, but don't worry, you can easily save the file with this effect:
```
save nbt file of %nbtcompounds%
```
EX:
```vb
save nbt file of {_nbt}
```

Common practice for not only playing around, but for normal NBT things, you may want to create a compound from a string of NBT, which can be done in the same way, make sure you escape your quotes if there are any!

```vb
set {_nbt} to nbt compound of "{SomeKey:5b,SomeOtherKey:""Look! I escaped the quotes!""}"
```
