**NBTCompounds** are an advanced NBT object which offers more functionality than the normal NBT strings.   

# Get
So how do we get an NBT compound? Well its simple.   
We can get the compound from a block (tile/block entity, such as a furnace, hopper, campfire, etc), entity, item or a new compound from a string.   
The optional `copy` will return a copy of the NBT compound. This is useful when you don't want to manipulate the actual NBT compound of the object.    
Do note that NBT compounds of items and files will always return a copy.   
Syntaxes:
```vb
nbt compound [copy] (of|from) %blocks/entities/itemtypes/itemstacks/slots/strings%
nbt compound (of|from) file[s] %strings%
```
Examples:
```vb
set {_n} to nbt compound of target block of player
set {_n} to nbt compound of event-entity
set {_n} to nbt compound of player's tool
set {_n} to nbt compound of (diamond sword of unbreaking 2 named "Mr Strong Stuff")
set {_n} to nbt compound from "{}" #creates a blank compound
set {_n} to nbt compound from "{name:""blah"",age:1b}" #creates a compound from a string
set {_n} to nbt compound from {some::old::nbt::string::variable}
set {_n} to nbt compound of file "world/playerdata/some-uuid.dat"
```

# Tags
Tags allow us to get/set/delete different parts of the NBT compound.   
## Get
If we need to get the specific element of an NBT compound, we simply grab its tag.   
Syntax:
```vb
tag %string% of %nbtcompound%
```
For the sake of this tutorial, we're going to use a made up NBT compound:
```
{name:"ShaneBee",health:10.0,pos:[1,64,1]}
```
So let's say you wanna get the name from the compound:
```vb
set {_name} to tag "name" of {_nbt}
```
This will return the string "ShaneBee". This getter will return the correct type, if its a list, use a list variable.
```vb
set {_pos::*} to tag "pos" of {_nbt}
```
This will return the pos tag as a list `1, 64 and 1`   

## Set
Need to change a tag? No problem.
ex:
```vb
set tag "name" of {_nbt} to "Bob"
```
If the NBT compound is from an entity/block, it will update it directly. Items on the other hand will not update (silly NBT), you will need to replace the item.   
ex:
```vb
set {_nbt} to nbt compound of player's tool
set tag "SomeTag" of {_nbt} to 10
set player's tool to item from nbt {_nbt}
```

## Delete
Need to delete a tag? Yeah, we can do that too. 
ex:
```vb
delete tag "SomeTag" of {_nbt}
```
Be careful when deleting tags from entities/blocks as it may screw them up. In most cases, Minecraft should default the value, but you never know.

# Entity/Block(TileEntity) Custom Tags
**NOTE**: This is only supported on Minecraft 1.14+    

Vanilla Minecraft does not natively support custom NBT on blocks and entities. With some hacky methods I was able to make this work. That said, this system is a little more confusing that other methods. You will not be able to put your custom tags wherever you want all willy nilly, they will need to hang out in the `custom` tag. This tag is specific to SkBee.   

Setting nested tags is currently not supported but getting them is. 

## Get
Like the rest of NBT you can simply get the custom NBT compound, which will store all of your custom tags.
```vb
set {_nbt} to nbt compound of target entity
set {_custom} to tag "custom" of {_nbt}
```
This will retrieve the custom NBT compound.  
 
You can also get nested tags:
```vb
set {_p} to tag "custom;points" of {_nbt}
```

## Set
You won't be able to set nested custom tags, ex:
```vb
set tag "custom;points" of {_nbt}
```
Due to the hacky methods for using custom tags, this is just not supported right now.    
You will need to retrieve the custom compound, and then add to it as you see fit, then you will set that compound back to your main compound.   
```vb
set {_custom} to tag "custom" of {_nbt}
set tag "points" of {_custom} to 10
set tag "game" of {_custom} to "MyGame"
set tag "custom" of {_nbt} to {_custom}
```

## Add
You can add to the custom tag if you'd like
```vb
add "{custom:{points:10,game:""MyGame""}}" to nbt of target entity
```

## Delete
If you delete the custom tag:
```vb
delete tag "custom" of {_nbt}
```
This will just clear the tag out.
If you wish to remove a nested part, you will need to retrieve, delete, set back:
```vb
set {_c} to tag "custom" of {_nbt}
delete tag "points" of {_c}
set tag "custom" of {_nbt} to {_c}
```

