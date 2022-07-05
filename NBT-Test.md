NBT is a way in which you can store arbitrary information on different things within the game.

# What is NBT?

NBT actually stands for Named Binary Tag, it's the standard Notch developed for the game long ago. The main use of NBT is to store information on blocks, entities and items, for example; entities use NBT to store their equipment, blocks use it to store the items in their inventory and items use it to store things like name and lore.

## What Does NBT Look Like?

NBT is known as a key-value system, which means the way it stores things is as a key-value pair, you access information via its key and you get the value in return.

The way you read NBT is very simple, a basic example is:

```vb
{MyKey:5}
```

Now, this is referred to as a compound, in the example it only has one key which is `MyKey` and the value of that is `5`. Now of course you can add as many other keys and values as you want:

```vb
{MyKey:5, MyOtherKey:"Hello World!"}
```

The neat part about nbt is that you can put compounds within compounds, literally adding another layer onto what you have already:

```vb
{MyKey:5, MyOtherKey:"Hello World!", AnotherKey:{WowLook:"I'm inside a tag!"}}
```

## Datatypes in NBT

Now that you know how to recognize and read nbt, I think we should get into the types of data NBT can use and show some examples of each. Most values are suffixed with a letter that tells you the datatype, such as `1b`.

### **Byte**

Likely the most common datatype seen by players, it can only be a whole number and can range from `-128` to `127`, the game mainly uses this type for boolean states (`true`/`false`).

Vanilla example:

```vb
{NoGravity:1b}
```

### **Float**

Less common datatype both seen or used, it ranges from `1.40239846x10^-45` to `3.40282347x10^38`.

Vanilla example:

```vb
{Health:20.0f}
```

### **Double**

Less common datatype, ranges from `4.9406564584124654x10^-324` to `1.7976931348623157x10^308`.

Vanilla example:

```vb
{Motion:[0.0d,0.0d,0.0d]}
```

### **Integer**

Uncommon datatype, ranges from `-2,147,483,648` to `2,147,483,647`.

Vanilla example:

```vb
{UUID:[I;1514381575,-829078129,-1576973377,-636724600]}
```

### **Long**

Uncommon datatype, ranges from `-9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`.

Vanilla example:

```vb
{UUIDMost:6504219341755860367L}
```

### **Short**

Sorta common datatype, ranges from `-32,768` to `32,767`.

Vanilla example:

```vb
{SleepTimer:0s}
```

### **String**

Very common datatype, used for anything involving items or just text in general.

Vanilla example:

```vb
{id:"minecraft:stone"}
```

### **Compound**

Common datatype, describes an entire compound with any tags inside, common use is for a compound within a compound.

Vanilla example:

```vb
{tags:{Damage:0}}
```

### **Array**

Array can be thought of as just a list of things, in NBT an array can only have 1 datatype inside, meaning you cannot mix datatypes within the same array. Arrays use square brackets `[ ]` to enclose the data separated with commas.

Vanilla examples:

```vb
{Rotation:[0.0f,0.0f]}
```
Example of an array of floats

```vb
{Items:[{id:"minecraft:stone",Count:1b,Slot:0b},{id:"minecraft:dirt",Count:5b,Slot:3b}]}
```
Example of an array of compounds

# Getting Values

So now that you know what NBT looks like and a bit of how it works, now it's time to get into getting the values of a key (aka tag) and entire compounds of things, which is actually very simple to do.

## Getting The Compound of Something

Commonly when dealing with NBT compounds, you will want to get the compound of something to then manipulate it later on, luckily thats very easy to do with the `nbt compound` expression.

The expression allows you to get the compound of many things, including entities, blocks and items.

For example if you wanted to get the nbt compound of the item you are holding:

```vb
set {_nbt} to nbt compound of player's tool
```

Same goes for blocks and entities:

```vb
set {_nbt} to nbt compound of target block
```

```vb
set {_nbt} to nbt compound of target entity
```

Common practice for not only playing around, but for normal NBT things, you may want to create a compound from a string of NBT, which can be done in the same way, make sure you escape your quotes if there are any!

```vb
set {_nbt} to nbt compound of "{SomeKey:5b,SomeOtherKey:""Look! I escaped the quotes!""}"
```

Now that's great for getting the compound when you want to manipulate it, but what if you just wanted to see the compound for debugging purposes? Well you can just send the NBT compound in chat but that may be difficult to read, so SkBee offers a `pretty nbt` expression which adds some color to make it easier to read and follow:

```vb
send pretty nbt of nbt compound of player's tool
```

[insert image here]

You can even add a character for it to be split at, formatting it like JSON:

```vb
send pretty nbt of nbt compound of players's tool with split " "
```

[insert image here]


## Getting Values of Keys

If we have an example such as

```vb
{MyKey:"MyValue"}
```

We can get `"MyValue"` by specifying the key its apart of, in this case that would be `MyKey`

```vb
set {_value} to tag "MyKey" of {_nbtCompound}
```

## Embedded Tags

"But what if the tag I want to access is within another tag?" I hear you say, well luckily traversing upwards through tags is surprisingly easy.

If we have an example such as

```vb
{MyKey:"MyValue",MyOtherKey:{SomeOtherOtherKey:5b}}
```

And we want to get the value of the `SomeOtherOtherKey` key, we need to first traverse upwards in the `MyOtherKey` tag which can be done with a semicolon `;`


```vb
set {_value} to tag "MyOtherKey;SomeOtherOtherKey" of {_nbtCompound}
```

You can use any amount of semicolons `;` when traversing upwards in tags, ex: `SomeTag;AnotherTag;AnotherAnotherTag;TheFinalTag`


## Notes
When getting the value of a tag, it will be converted to the suitable datatype for Skript, except when getting the value of a tag where the value is a compound, that will stay as the NBT compound datatype.

When getting the value of a tag where the value is an array, it will be automatically converted into a Skript list of that datatype, including when the array is of compounds

# Setting Keys

Now to the fun part, we got getting tags out of the way, now we get to start manipulating the values. The same expression is used to set values, but theres an option to be implicit or explicit with the datatypes.

## Implicit

For the sake of example, we will be creating an empty base compound from a string and performing the modifications on that. Now the syntax is probably what you expected already.

### **Single Tags**

```vb
set {_nbt} to nbt compound of "{}"

set tag "MyKey" of {_nbt} to 5

send pretty nbt of {_nbt}
```

Now, the output should look like `{MyKey:5b}`, notice how SkBee automagically made the datatype a byte.

### **Multiple Tags**

Of course this will work for all the other types of data NBT supports, such as strings and floats:

```vb
set {_nbt} to nbt compound of "{}"

set tag "MyKey" of {_nbt} to 5.6

set tag "MyOtherKey" of {_nbt} to "Hello World!"

send pretty nbt of {_nbt}
```

The output should look something like `{MyOtherKey:"Hello World!",MyKey:5.6f}`

### **Arrays**

And the way you make an array follows the same method, just make sure you don't mix datatypes in the same array like mentioned previously!

```vb
set {_nbt} to nbt compound of "{}"

set tag "MyKey" of {_nbt} to 1, 2, 3 and 4

send pretty nbt of {_nbt}
```

And the output should look like `{MyKey:[1, 2, 3, 4]}`

## Explicit

Now, above shows how to set the values by being implicit, where SkBee will find the best suitable type, but sometimes you want to be explicit in the datatype of the tag.

### **Single Tags**

```vb
set {_nbt} to nbt compound of "{}"

set int tag "MyKey" of {_nbt} to 5

send pretty nbt of {_nbt}
```

Now, the output should look like `{MyKey:5}`, notice how the `b` is no longer present.

### **Multiple Tags**

Of course this will work for all the other types of data NBT supports, such as strings and floats:

```vb
set {_nbt} to nbt compound of "{}"

set double tag "MyKey" of {_nbt} to 5.6

set long tag "MyOtherKey" of {_nbt} to 123456789

send pretty nbt of {_nbt}
```

The output should look something like `{MyOtherKey:123456789L,MyKey:5.6d}`

### **Arrays**

And the way you make an array follows the same method, you just need to suffix the datatype with `list` after. Just make sure you don't mix datatypes in the same array like mentioned previously!

```vb
set {_nbt} to nbt compound of "{}"

set byte list tag "MyKey" of {_nbt} to 1, 2, 3 and 4

send pretty nbt of {_nbt}
```

### **Compounds**

```vb
set {_nbt} to nbt compound of "{}"
set {_nbt2} to nbt compound of "{Yay:1b}"

set compound tag "MyKey" of {_nbt} to{_nbt2}

send pretty nbt of {_nbt}
```

And the output should look like `{MyKey:{Yay:1b}}`