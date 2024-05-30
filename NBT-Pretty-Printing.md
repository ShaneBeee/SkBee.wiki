Find NBT compounds really hard to read when you send to player and/or console?   
For example, here is what printing the NBT of an item would look like:      
<img width="842" alt="Screenshot 2024-05-29 at 11 31 55 PM" src="https://github.com/ShaneBeee/SkBee/assets/20008482/11df4dc5-4532-438d-ae7f-915a9ff15af0">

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
<img width="842" alt="Screenshot 2024-05-29 at 11 31 01 PM" src="https://github.com/ShaneBeee/SkBee/assets/20008482/49758c50-f2aa-439b-95fb-370a7a74a06f">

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
<img width="620" alt="Screenshot 2024-05-29 at 11 29 34 PM" src="https://github.com/ShaneBeee/SkBee/assets/20008482/9fb5376c-c5f4-45d5-a02f-5eb8486f3a99">      
Oh.... now that's just fancy shmancy!!