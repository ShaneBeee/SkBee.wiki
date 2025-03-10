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