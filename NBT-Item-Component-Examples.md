This wiki explains how you can use Minecraft's Item Component system to create custom items.     
## Table of Contents
- [**Food**](https://github.com/ShaneBeee/SkBee/wiki/NBT-Item-Component-Examples#food) Make a food item.

## FOOD
This example shows how you can make a food item.     
See the [**Food Component**](https://minecraft.wiki/w/Data_component_format#food) on McWiki for full details.     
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