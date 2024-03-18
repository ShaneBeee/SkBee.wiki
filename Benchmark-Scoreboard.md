## Periodical Scoreboard
This scoreboard updates all players every tick.    
This is generally not a good way to do it for multiple reasons:
- Every tick is a bit (ok a LOT) overkill
- We're setting lines of a scoreboard that aren't even changing
```vb
on join:
	# this is just to setup our fake scores
	set {-var::one::%uuid of player%} to 1
	set {-var::two::%uuid of player%} to 2
	set {-var::three::%uuid of player%} to 3
	set {-var::four::%uuid of player%} to 4

every tick:
	loop all players:
		set title of scoreboard of loop-player to "this is a title"
		set line 15 of scoreboard of loop-player to "&7Player:"
		set line 14 of scoreboard of loop-player to name of loop-player
		set line 13 of scoreboard of loop-player to "Points:"
		set line 12 of scoreboard of loop-player to "&7- &b%{-var::one::%uuid of loop-player%}%"
		set line 11 of scoreboard of loop-player to "Score:"
		set line 10 of scoreboard of loop-player to "&7- &b%{-var::two::%uuid of loop-player%}%"
		set line 9 of scoreboard of loop-player to "KDR:"
		set line 8 of scoreboard of loop-player to "&7- &b%{-var::three::%uuid of loop-player%}%"
		set line 7 of scoreboard of loop-player to "Blerp:"
		set line 6 of scoreboard of loop-player to "&7- &b%{-var::four::%uuid of loop-player%}%"
		set line 5 of scoreboard of loop-player to "IP: play.myserver.com"
```

### Spark Image:
50 players online, here is how it holds up.
<img width="1322" alt="Screenshot 2024-03-18 at 2 15 10 PM" src="https://github.com/ShaneBeee/SkBee/assets/20008482/4ff65f16-18a6-4e51-a33d-69c8d7f7d47e">
