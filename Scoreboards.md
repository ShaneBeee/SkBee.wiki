# Effects
## Title
You can set the title of a scoreboard.   
- set title of %players%'s [score]board[s] to %string%   
`set title of player's scoreboard to "MyServer"`   
`set title of all players' scoreboards to "Our Serberder!`

## Lines
You can set or delete the lines of scoreboards.   
**Note:** Line 15 is top line 1 is bottom. 
- set line %number% of %players%'s [score]board[s] to %string%   
`set line 1 of player's scoreboard to "this is a line"`   
`set line 3 of all players' scoreboards to "hey, more lines"`


- delete line %number% of %players%'s [score]board[s]   
`delete line 1 of player's scoreboard`   
`delete line 15 of all players' scoreboards`

## Clear Board
You can clear entire scoreboards.   
**Note:** Unlike some scoreboard addons, you do **NOT** need to clear/wipe the player's board each time you set lines.   
This is only used if you happen to want to clear their board.
- clear %players%'[s] [score]board[s]
- clear [score]board[s] of %players%     
`clear scoreboard of player`   
`clear scoreboards of all players`

## Toggle Board
You can toggle a scoreboard on or off.   
When toggled off, a player won't see their scoreboard.   
This helps when you want to create a command for player's to toggle their board on or off without having to worry about wiping and all that.
- toggle [score]board[s] of %players% [to] (0¦on|1¦off)
- toggle %players%'[s] [score]board[s] [to] (0¦on|1¦off)   
`toggle scoreboard of player on`   
`toggle scoreboard of all players' off`

# Conditions
## Scoreboard is on
Check if a player's scoreboard is currently toggled on or not
- scoreboard of %player% is on
- scoreboard of %player% is(n't| not) on   
```vb
if scoreboard of player is on:
    toggle scoreboard of player off
```
