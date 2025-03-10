This page contains information regarding running SkBee on a Folia server.  
> [!WARNING]
> This is not actually in SkBee yet, please see https://github.com/ShaneBeee/SkBee/pull/763

> [!IMPORTANT]
> As of Skript's current state (Skript 2.10.2), Skript does not run on Folia.  
> SkBee is prepared for when Skript actually does work on Folia.

## NOTES:
- I have done a moderate amount of testing, things work but can easily break.
- Due to Folia spreading things out between different threads, you need to be extra careful how you're handling world changes.   
You can easily get thread errors if you’re doing things on the wrong thread.

## DISABLED:
Some elements are disabled due to Folia not currently supporting them
- World Creator
- Chunk Generator
- Scoreboard/Teams (vanilla, not Fastboard)

## CHANGED:
- Runnable Task/While loop sections have support for global/regional/entity schedulers
  - You will need to use the appropriate scheduler to prevent async errors

# REGIONS:
This section will talk about how Skript differs on a Folia server.

> [!CAUTION]
> This section is written assuming you understand Folia's ticking regions.  
> If you don't... maybe you shouldn't be using Folia, or at least shouldn't be writing code for it.  

## Region Types:
There are 2 types of regions to be concerned with.
1) *Global Region* = This is a region that covers tasks not linked to blocks/players. This region is used for world related tasks such as weather, time, etc.
2) *Local Region* = The world is broken up into regions based on where the player is. These regions are used for entity/block related tasks, basically anything that has to do with something in a specific spot vs. across the entire world.

## Current Region:
When executing Skript code, you need to ensure your code is executed in the correct region.  
Some elements will require special attention, mostly Blocks and Entities.   
You will NOT be able to modify an entity/block outside of its owning region.  
If you do, your console will get spammed with region threading errors.  

## Determining Current Region:
There are a few ways regions can be determined:
### Events:  
Depending on the event you are listening to, the region will most likely be determined for you.  
For example, entity based events, the current region will be the region at the entity involved in the event.  
For block based events, the current region will be the region at the block in the event.  

### Commands:
If the command is run by a player, the current region will be the region at the player.  
If the command is run by console, the current region will be the *global* region.

## Checking Current Region:
You can check if an entity/block/location is owned by a current region using [Owned by Current Region]() condition.  
If this returns false, you will have to pass off to the correct region or your code will fail.

Let's look at some ways your code can cause issues:
1) Let's pretend you are listening to a break event... if you were to set a block 1000s of blocks away from this (for whatever reason), you're going to get a thread error in console (meaning you are attempting to set a block outside of the current region).  
You are going to want to pass this off to another region, this can be done with run tasks (Hopefully Skript will also implement something for this).

2) Let's say you listen to some event or even use a command... if you were to teleport a player far far away and then set the block below the player, you will get a thread error, because the current region is at the location the player teleported from, you haven't moved the region yet. In this scenario you'd have to pass off to the new region using a run task.