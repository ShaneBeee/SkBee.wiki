As of Minecraft 1.20.5, hiding attributes with item flags no longer works for vanilla attribute modifiers.     
This is caused by Mojang not properly writing the attribute modifier component.    

Here are a few workarounds:

# Remove Vanilla Attribute Modifiers
A simple solution is just removing the vanilla attribute modifiers from the item.    
> [!IMPORTANT]
> Keep in mind this will remove all vanilla modifiers. If you want to keep vanilla modifiers, see [**Copy/Hide Vanilla Modifiers**](https://github.com/ShaneBeee/SkBee/wiki/Tricks-Hide-Attribute-Modifiers#copy-vanilla-modifiers-and-hide)
```applescript
set {_i} to diamond sword with nbt from "{""minecraft:attribute_modifiers"":[]}"
```
This appears to not work for armor items (Due to how attribute modifiers are handled internally), see next method.

# Apply Empty Modifier and Hide It
Another solution is adding a useless modifier then hiding it.
```applescript
set {_i} to diamond boots

apply attribute modifier to {_i}:
	id: "my_mod:scale"
	attribute: scale
	amount: 0.0
	slot: feet_slot_group
	operation: add_number
# After applying the modifier, we can now hide in tooltip
add hide attributes to item flags of {_i}
give player {_i}
```

# Copy/Hide Vanilla Modifiers
This method will copy the vanilla attribute modifiers into the item and then hide them
```applescript
set {_i} to diamond boots

# Add all the vanilla modifiers to the custom modifiers of the item
loop all attribute types:
	add default loop-value modifier of {_i} to loop-value modifier of {_i}

# Then hide them
add hide attributes to item flags of {_i}
give player {_i}
```