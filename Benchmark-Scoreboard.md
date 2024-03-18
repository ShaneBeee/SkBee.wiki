## Crappy Scoreboard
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

Spark Image:
