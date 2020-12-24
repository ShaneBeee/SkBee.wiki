Attribute modifiers allow you to add instructions to an item, which will modify the attributes of a player. In this tutorial, we will modify the player's max health for example.

This is a simple function which will give us an iron chest plate, which will add 10 to the player's max health:
```vb
function healthPlate() :: itemtype:
	set {_i} to iron chestplate
	set {_n} to nbt compound of {_i}
	set {_a::*} to tag "tag;AttributeModifiers" of {_n}
	add nbt compound of "{AttributeName:""generic.max_health"",Amount:10,Operation:0,Slot:chest,UUID:[I;-1201124,10148,125632,-20296],Name:""generic.max_health""}" to {_a::*}
	add nbt compound of "{}" to {_a::*}
	set tag "tag;AttributeModifiers" of {_n} to {_a::*}
	return nbt item from {_n}
```

Let's break it down.

This here just sets a variable to a new item. If you are stuck here, god help you!
```vb
set {_i} to iron chestplate
```

Now we need to get the NBT of that item:
```vb
set {_n} to nbt compound of {_i}
```

With me so far? Good!

Let's get our attributes
```vb
set {_a::*} to tag "tag;AttributeModifiers" of {_n}
```
Here we're just creating a list of the attribute modifiers currently on the tool. Since this is a new tool, its actually just going to be an empty list, but in case you are adding to an already defined tool, let's just grab it.


Now let's add a modifier:
```vb
add nbt compound of "{AttributeName:""generic.max_health"",Amount:10,Operation:0,Slot:chest,UUID:[I;-1201124,10148,125632,-20296],Name:""generic.max_health""}" to {_a::*}
```
This may seem daunting but it's actually easy, you can use a website like [**This one**](https://www.gamergeeks.nz/apps/minecraft/give-command-generator) to create your attribute modifiers.    
Now all we are doing is adding this modifier to our list.

Now this part (which may be confusing):
```vb
add nbt compound of "{}" to {_a::*}
```
Here we are just adding an empty compound to the list. In the event the list is empty, and we only add 1 compound, the NBT will not treat it as a list, but as a single compound, which won't work. This empty compound just forces it to be a list, just in case.

Now we just want to set that list back to our NBT:
```vb
set tag "tag;AttributeModifiers" of {_n} to {_a::*}
```
This just set the attribute modifiers tag in our NBT to the list we created.


Last but not least:
```vb
return nbt item from {_n}
```
We're just returning an nbt item from the nbt.