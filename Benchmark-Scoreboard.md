> [!IMPORTANT]
> All benchmarks on this page include the following:
> - 50 players online
> - Only the test code shown below is used on the server, no other scripts
> - Plugins on the server include Skript, SkBee, Spark and StressTestBots (used to create fake players to test)
> - Spark profilers were run for 60 seconds

# Periodical Scoreboard:
This scoreboard updates all players every tick.    
This is generally not a good way to do it for multiple reasons:
- Every tick is a bit (ok a LOT) overkill
- We're setting lines of a scoreboard that aren't even changing
<details>
  <summary>Code</summary>

```vb
on join:
    # this is just to setup our fake scores
    set {-var::one::%uuid of player%} to 1
    set {-var::two::%uuid of player%} to 2
    set {-var::three::%uuid of player%} to 3
    set {-var::four::%uuid of player%} to 4

every tick:
    loop all players:
        set title of fastboard of loop-player to "this is a title"
        set line 1 of fastboard of loop-player to "&7Player:"
        set line 2 of fastboard of loop-player to name of loop-player
        set line 3 of fastboard of loop-player to "Points:"
        set line 4 of fastboard of loop-player to "&7- &b%{-var::one::%uuid of loop-player%}%"
        set line 5 of fastboard of loop-player to "Score:"
        set line 6 of fastboard of loop-player to "&7- &b%{-var::two::%uuid of loop-player%}%"
        set line 7 of fastboard of loop-player to "KDR:"
        set line 8 of fastboard of loop-player to "&7- &b%{-var::three::%uuid of loop-player%}%"
        set line 9 of fastboard of loop-player to "Blerp:"
        set line 10 of fastboard of loop-player to "&7- &b%{-var::four::%uuid of loop-player%}%"
        set line 11 of fastboard of loop-player to "IP: play.myserver.com"
```
</details>

## Spark Profile:
Here is how that code affects the server. Not too bad, but could be better.  
(Averaging 7.8% of the server's tick)
<img width="1312" height="274" alt="Screenshot 2026-04-21 at 3 33 59 PM" src="https://github.com/user-attachments/assets/45943363-bda4-4ec9-bcc8-f4bc96e995b6" />


# While Loop Scoreboard:
This way to do scoreboards spreads out the work load a bit.   
<details>
  <summary>Code</summary> 

```vb
on join:
    while player is online:
        set title of fastboard of player to "this is a title"
        set line 1 of fastboard of player to "&7Player:"
        set line 2 of fastboard of player to name of player
        set line 3 of fastboard of player to "Points:"
        set line 4 of fastboard of player to "&7- &b%{-var::points::%uuid of player%}%"
        set line 5 of fastboard of player to "Score:"
        set line 6 of fastboard of player to "&7- &b%{-var::score::%uuid of player%}%"
        set line 7 of fastboard of player to "KDR:"
        set line 8 of fastboard of player to "&7- &b%{-var::kdr::%uuid of player%}%"
        set line 9 of fastboard of player to "Blerp:"
        set line 10 of fastboard of player to "&7- &b%{-var::blerp::%uuid of player%}%"
        set line 11 of fastboard of player to "IP: play.myserver.com"
        wait 1 tick
```
</details>

## Spark Profile:
Ouchie momma! This one is even higher than the previous one, nearly twice as stressful.      
This would be caused due to a massive amount of waits (internally these are scheduled tasks).  
(Averaging 19.13% of the server's tick)
<img width="1312" height="335" alt="Screenshot 2026-04-21 at 3 39 29 PM" src="https://github.com/user-attachments/assets/07a7f844-9ab0-4fc6-b2b4-177b264fbd68" />


# Repeating While Loop Scoreboard:
This way to do scoreboards spreads out the work load a bit.    
This is very much the same as a while loop scoreboard, but using SkBee's repeating while loop.   
Each while loop has 1 scheduler, vs the other method which creates a new scheduler for every `wait 1 tick`.  
<details>
  <summary>Code</summary> 

```vb
on join:
    while player is online repeating every 1 tick:
        set title of fastboard of player to "this is a title"
        set line 1 of fastboard of player to "&7Player:"
        set line 2 of fastboard of player to name of player
        set line 3 of fastboard of player to "Points:"
        set line 4 of fastboard of player to "&7- &b%{-var::points::%uuid of player%}%"
        set line 5 of fastboard of player to "Score:"
        set line 6 of fastboard of player to "&7- &b%{-var::score::%uuid of player%}%"
        set line 7 of fastboard of player to "KDR:"
        set line 8 of fastboard of player to "&7- &b%{-var::kdr::%uuid of player%}%"
        set line 9 of fastboard of player to "Blerp:"
        set line 10 of fastboard of player to "&7- &b%{-var::blerp::%uuid of player%}%"
        set line 11 of fastboard of player to "IP: play.myserver.com"
```
</details>

## Spark Profile:
This one looks like it's worse than the while loop version, but this one is better.  
SkBee and Skript are actually sharing the same metric here.     
(Averaging 10.97% of the server's tick)
<img width="1312" height="319" alt="Screenshot 2026-04-21 at 3 48 36 PM" src="https://github.com/user-attachments/assets/59a35052-02c9-4a79-b3a8-52a35a663d84" />


# On The Fly Scoreboard:
In this version, we have created a scoreboard function and only update it when something on the scoreboard actually needs updating.
<details>
  <summary>Code</summary>

```vb
function updateBoard(p: player):
    set title of fastboard of {_p} to "this is a title"
    set line 1 of fastboard of {_p} to "&7Player:"
    set line 2 of fastboard of {_p} to name of {_p}
    set line 3 of fastboard of {_p} to "Points:"
    set line 4 of fastboard of {_p} to "&7- &b%{-var::points::%uuid of {_p}%}%"
    set line 5 of fastboard of {_p} to "Score:"
    set line 6 of fastboard of {_p} to "&7- &b%{-var::score::%uuid of {_p}%}%"
    set line 7 of fastboard of {_p} to "KDR:"
    set line 8 of fastboard of {_p} to "&7- &b%{-var::kdr::%uuid of {_p}%}%"
    set line 8 of fastboard of {_p} to "Blerp:"
    set line 10 of fastboard of {_p} to "&7- &b%{-var::blerp::%uuid of {_p}%}%"
    set line 11 of fastboard of {_p} to "IP: play.myserver.com"

on join:
    updateBoard(player)

on break:
    add 1 to {-var::blerp::%uuid of player%}
    updateBoard(player)

on place:
    add 1 to {-var::points::%uuid of player%}
    updateBoard(player)

on death of player:
    if attacker is a player:
        add 1 to {-var::kdr::%uuid of victim%}
        add 1 to {-var::score::%uuid of attacker%}
        updateBoard(attacker)
        updateBoard(victim)
```
</details>

## Spark Profile:
As you can see in this image, there are significant performance improvements.    
(This one was a bit more difficult to actually benchmark due to the bots not actually breaking blocks or doing anything, but I ran around killing them just so something was happening)    
(Averaging 0.43% of the server's tick)
<img width="1312" height="319" alt="Screenshot 2026-04-21 at 3 43 35 PM" src="https://github.com/user-attachments/assets/98157708-b767-4bd8-a5ac-c0c26993d8de" />

