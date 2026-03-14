> [!WARNING]
> This wiki relates to Minecraft **1.20.5+**

> [!IMPORTANT]
> SkBee now has a [**Profile Component**](https://skripthub.net/docs/?id=14507) which can be used to apply textures to a player head or mannequin

So you're looking to use some custom heads in your script?   
Cool, well let's look at how you do that. 

The main goal here is to set the player profile nbt component tag of the player head item to some data.    
You can read more about the profile component on [**McWiki**](https://minecraft.wiki/w/Data_component_format#profile)      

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
set {_n} to nbt from "{""minecraft:profile"":{id:[I;1012646827,1820739582,-1120930980,-1600539797],name:"""",properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDIzOGEyZWE0ZTk5OWM2OWQzZjQyMzdjOGY1MmRiNWFiZWNjMjI0Mzc0NWY5Yjg0M2ZiYjdmNjBjNmNlN2UyMCJ9fX0=""}]}}"
set {_i} to a player head with nbt {_n}
```
4b) Alternatively:
```vb
set {_i} to a player head
set {_n} to nbt of {_i}
add nbt compound of "{""minecraft:profile"":{id:[I;1012646827,1820739582,-1120930980,-1600539797],name:"""",properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDIzOGEyZWE0ZTk5OWM2OWQzZjQyMzdjOGY1MmRiNWFiZWNjMjI0Mzc0NWY5Yjg0M2ZiYjdmNjBjNmNlN2UyMCJ9fX0=""}]}}" to {_n}
give player 1 of {_i}
```

5) Now we can give the item to a player, or throw it in a GUI. Let's see an example.
```vb
command /monkeyman:
	trigger:
		set {_i} to a player head
		set {_n} to nbt of {_i}
		add nbt compound of "{""minecraft:profile"":{id:[I;1012646827,1820739582,-1120930980,-1600539797],name:"""",properties:[{name:""textures"",value:""eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDIzOGEyZWE0ZTk5OWM2OWQzZjQyMzdjOGY1MmRiNWFiZWNjMjI0Mzc0NWY5Yjg0M2ZiYjdmNjBjNmNlN2UyMCJ9fX0=""}]}}" to {_n}
		set name of {_i} to "&bMr Monkey"

		set {_g} to chest inventory with 1 rows named "Le Test"
		set slot 0 of {_g} to {_i}
		open {_g} to player
```

And there you go, Bob's your uncle    
<img width="464" alt="Screenshot 2024-04-25 at 11 51 34 PM" src="https://github.com/ShaneBeee/SkBee/assets/20008482/929e02c6-efa5-4037-863b-26bb83992c79">
