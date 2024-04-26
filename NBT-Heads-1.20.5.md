> [!WARNING]
> This page is currently a work in progress, most information here is incorrect

So you're looking to use some custom heads in your script?   
Cool, well looks look at how you do that.

1) First step is to find a head from a database, like [Minecraft-heads.com](https://Minecraft-heads.com)     
2) Copy the nbt portion of the command it gives into a text editor of your choice, should look like this
```
{"minecraft:profile":{id:[I;1012646827,1820739582,-1120930980,-1600539797],name:"",properties:[{name:"textures",value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDIzOGEyZWE0ZTk5OWM2OWQzZjQyMzdjOGY1MmRiNWFiZWNjMjI0Mzc0NWY5Yjg0M2ZiYjdmNjBjNmNlN2UyMCJ9fX0="}]}}
```
3) replace all the quotes `"` with double quotes `""`, should look like this
```vb
{""minecraft:profile"":{id:[I;1012646827,1820739582,-1120930980,-1600539797],name:"""",properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDIzOGEyZWE0ZTk5OWM2OWQzZjQyMzdjOGY1MmRiNWFiZWNjMjI0Mzc0NWY5Yjg0M2ZiYjdmNjBjNmNlN2UyMCJ9fX0=""}]}}
```
4) now we're going to create a simple head and apply this NBT to it.    
```vb
set {_n} to nbt compound from "{""minecraft:profile"":{id:[I;1012646827,1820739582,-1120930980,-1600539797],name:"""",properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDIzOGEyZWE0ZTk5OWM2OWQzZjQyMzdjOGY1MmRiNWFiZWNjMjI0Mzc0NWY5Yjg0M2ZiYjdmNjBjNmNlN2UyMCJ9fX0=""}]}}"
set {_i} to a player head with nbt {_n}
```
4b) Alternatively:
```vb
set {_i} to a player head
set {_n} to nbt compound of {_i}
add nbt compound of "{""minecraft:profile"":{id:[I;1012646827,1820739582,-1120930980,-1600539797],name:"""",properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDIzOGEyZWE0ZTk5OWM2OWQzZjQyMzdjOGY1MmRiNWFiZWNjMjI0Mzc0NWY5Yjg0M2ZiYjdmNjBjNmNlN2UyMCJ9fX0=""}]}}" to {_n}
give player 1 of {_i}
```

5) Now we can give the item to a player, or throw it in a GUI. Let's see an example.
```vb
command /test:
	trigger:
		set {_i} to a player head
		set {_n} to nbt compound of {_i}
		add nbt compound of "{SkullOwner:{Id:[I;560730361,-2039592014,-1344041958,-1058039007],Properties:{textures:[{Value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZDc1MzA1NmVjYzEyYjY0MWJhNmE1Y2JkZjUwMzlkZWRlYzQ5MmFjNGZiNTgzNTQ1N2QzYTRlNDMyMmJkYjNkIn19fQ==""}]}}}" to {_n}
		
		open chest inventory with 1 rows named "Le Test" to player
		set slot 0 of current inventory of player to {_i}
```

And there you go, Bob's your uncle    
<img width="464" alt="Screenshot 2024-04-25 at 11 51 34 PM" src="https://github.com/ShaneBeee/SkBee/assets/20008482/929e02c6-efa5-4037-863b-26bb83992c79">
