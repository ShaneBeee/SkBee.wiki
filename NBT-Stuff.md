# Pretty Printing
Find NBT compounds really hard to read when you send to player and/or console?   
For example, here is what printing the NBT of an item would look like:
![](https://i.imgur.com/IphORF1.png)
EEEK... that is so hard to read.   

So let's throw in some pretty printing.    
Syntax:
```vb
pretty nbt (of|from) %nbtcompounds/strings%
```
Examples:
```vb
set {_p} to pretty nbt of {_nbt} 
send pretty nbt from {_nbt} to console
send "NBT: %pretty nbt from {_nbt}%" to player
```
How it looks:
![](https://i.imgur.com/YvmQOQG.png)
ooOOoo that looks nicer.   

Wanna take it another step further? Well, we can use pretty printing with a split. This splits the string into a format similar to JSON pretty printing.   
Syntax:
```vb
pretty nbt (of|from) %nbtcompounds/strings% (with|using) split %string%
```
For the string part, simply choose what you want to split with. This can be 1 space, 2 spaces, a hyphen, whatever.   
Examples:
```vb
set {_p} to pretty nbt of {_nbt} with split " "
send pretty nbt from {_nbt} with split "==" to console
send "NBT: %pretty nbt from {_nbt} with split "" ""%" to player
```
How it looks:
![](https://i.imgur.com/0TAiWWm.png)
Oh.... now that's just fancy shmancy!!