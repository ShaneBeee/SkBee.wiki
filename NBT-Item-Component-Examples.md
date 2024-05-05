This wiki explains how you can use Minecraft's Item Component system to create custom items.     
## Table of Contents
- [**Food**](https://github.com/ShaneBeee/SkBee/wiki/NBT-Item-Component-Examples#food) Make a food item.
- [**Tool**](https://github.com/ShaneBeee/SkBee/wiki/NBT-Item-Component-Examples#tool) Make a tool item.

## FOOD
This example shows how you can make a food item.     
See [**Food Component**](https://minecraft.wiki/w/Data_component_format#food) on McWiki for full details.     
### One line method:    
```vb
set {-ifood} to stick with nbt from "{""minecraft:food"":{eat_seconds:1.5f,effects:[{effect:{amplifier:2b,duration:200,id:""minecraft:poison"",show_icon:0b,show_particles:0b}}],nutrition:3,saturation:3.0f}}"
```

### Compound method
```AppleScript
# Create an empty compound
set {_n} to empty nbt compound
# Get the "Minecraft:food" component
set {_food} to compound tag "minecraft:food" of {_n}
# Set all the food properties
set float tag "saturation" of {_food} to 3
set int tag "nutrition" of {_food} to 3
set float tag "eat_seconds" of {_food} to 1.5

# Create an empty component to put our effects in
set {_e} to empty nbt compound
set string tag "effect;id" of {_e} to "minecraft:poison"
set byte tag "effect;amplifier" of {_e} to 2
set int tag "effect;duration" of {_e} to 200
set byte tag "effect;show_particles" of {_e} to 0
set byte tag "effect;show_icon" of {_e} to 0
# Apply the effects to our food
set compound list tag "effects" of {_food} to {_e}

# Create an item with food properties
set {YummyStick} to stick with nbt {_n}
```

## Tool
This example shows how you can make a tool item.   
See [**Tool Component**](https://minecraft.wiki/w/Data_component_format#tool) on McWiki for full details.    

### One line method
```applescript
set {MyCoolTool} to stick with nbt from "{""minecraft:damage"":0,""minecraft:max_damage"":234,""minecraft:max_stack_size"":1,""minecraft:tool"":{damage_per_block:2,default_mining_speed:3.5f,rules:[{blocks:[""minecraft:grass_block"",""minecraft:dirt_path"",""minecraft:dirt""],correct_for_drops:1b,speed:10.0f},{blocks:[""minecraft:stone"",""minecraft:cobblestone"",""minecraft:granite""],correct_for_drops:1b,speed:0.1f}]}}"
```

### Compound method
```applescript
# Create an empty compound
set {_n} to empty nbt compound
# Get the tool component of that compound
set {_tool} to compound tag "minecraft:tool" of {_n}
# Set the tool properties
set float tag "default_mining_speed" of {_tool} to 3.5
set int tag "damage_per_block" of {_tool} to 2

# Create an empty compound for our rule
# We're using a list var so we can create multiple rules
set {_rule::1} to empty nbt compound
set string list tag "blocks" of {_rule::1} to "minecraft:grass_block", "minecraft:dirt_path" and "minecraft:dirt"
set float tag "speed" of {_rule::1} to 10
set byte tag "correct_for_drops" of {_rule::1} to 1

set {_rule::2} to empty nbt compound
set string list tag "blocks" of {_rule::2} to "minecraft:stone", "minecraft:cobblestone" and "minecraft:granite"
set float tag "speed" of {_rule::2} to 0.1
set byte tag "correct_for_drops" of {_rule::2} to 1

# Apply our rules to our tool
set compound list tag "rules" of {_tool} to {_rule::*}

# Some other stuff
# Prevent stacking of tool
set int tag "minecraft:max_stack_size" of {_n} to 1
# How much durability our tool has
set int tag "minecraft:max_damage" of {_n} to 234
# Start with 0 damage (if this is excluded, the tool won't take damage)
set int tag "minecraft:damage" of {_n} to 0


set {MiningStick} to stick with nbt {_n}
```