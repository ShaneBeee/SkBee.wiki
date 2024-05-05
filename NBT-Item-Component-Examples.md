This wiki explains how you can use Minecraft's Item Component system to create custom items.     
## Table of Contents
- [**Food**](https://github.com/ShaneBeee/SkBee/wiki/NBT-Item-Component-Examples#food) Make a food item.

## FOOD
This example shows how you can make a food item.     
See the [**Food Component**](https://minecraft.wiki/w/Data_component_format#food) on McWiki for full details.     
```vb
# One line method
set {-ifood} to stick with nbt from "{""minecraft:food"":{eat_seconds:1.5f,effects:[{effect:{amplifier:2b,duration:200,id:""minecraft:poison"",show_icon:0b,show_particles:0b}}],nutrition:3,saturation:3.0f}}"

# Compound method
set {_n} to empty nbt compound
set {_food} to compound tag "minecraft:food" of {_n}
set float tag "saturation" of {_food} to 3
set int tag "nutrition" of {_food} to 3
set float tag "eat_seconds" of {_food} to 1.5
set {_e} to empty nbt compound
set string tag "effect;id" of {_e} to "minecraft:poison"
set byte tag "effect;amplifier" of {_e} to 2
set int tag "effect;duration" of {_e} to 200
set byte tag "effect;show_particles" of {_e} to 0
set byte tag "effect;show_icon" of {_e} to 0

set compound list tag "effects" of {_food} to {_e}

set {-i} to stick with nbt {_n}
```