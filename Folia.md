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

## REGIONS:
This section will talk about how Skript differs on a Folia server.

> [!CAUTION]
> This section is written assuming you understand Folia's ticking regions.  
> If you don't... maybe you shouldn't be using Folia, or at least shouldn't be writing code for it.  
  
The current region will be determined by the trigger of the code, in most cases this will be an event or a command.  
For commands, the region is determined by who issued the command.  
For events, the region will be determined based on where the event is called (For example, in block based events it's at the region of the block, for entity events, the region is at the entity involved in the event).  
You must ensure your code you are calling is in the same region.  

Let's look at some ways your code can cause issues:
1) Let's pretend you are listening to a break event... if you were to set a block 1000s of blocks away from this (for whatever reason), you're going to get a thread error in console (meaning you are attempting to set a block outside of the current region).  
You are going to want to pass this off to another region, this can be done with run tasks (Hopefully Skript will also implement something for this).

2) Let's say you listen to some event or even use a command... if you were to teleport a player far far away and then set the block below the player, you will get a thread error, because the current region is at the location the player teleported from, you haven't moved the region yet. In this scenario you'd have to pass off to the new region using a run task.