Table of contents:
- [Damageable](#Damageable)
- [Entity](#Entity)
- [InventoryHolder](#InventoryHolder)
- [ItemType](#ItemType)

# Damageable:
## health:
- **Description**: Represents the health of an entity.
- **Return Type**: number
- **Change Modes**: add, set, remove
- **Since**: INSERT VERSION
- **Examples**: 
```vb
set {_h} to health property of player
set health property of player to 10
add 1 to health property of player
remove 1 from health property of target entity
```



# Entity:
## name:
- **Description**: Represents the name of an entity.
- **Return Type**: text
- **Change Modes**: set, delete/clear
- **Since**: INSERT VERSION



# InventoryHolder:
## inventory contents:
- **Description**: Represents the contents of an object that holds an inventory.
- **Return Type**: item type
- **Change Modes**: add, set, remove, delete/clear
- **Since**: INSERT VERSION
- **Examples**: 
```vb
set {_i::*} to inventory contents property of player
add an apple to inventory contents property of player
remove all diamonds from inventory contents property of player
```



# ItemType:
## fire resistant:
- **Description**: Represents if an item is fire resistant. If true, it will not burn in fire or lava.
- **Return Type**: boolean (yes/no)
- **Change Modes**: set
- **Since**: INSERT VERSION
- **Examples**: 
```vb
set fire resistant property of {_i} to true
```

## item rarity:
- **Description**: Represents the different item rarities of an item (represented as a string).    
Options are: "common", "uncommon", "rare", "epic"    
Requires MC 1.20.5+
- **Return Type**: text
- **Change Modes**: set, delete/clear
- **Since**: INSERT VERSION
- **Examples**: 
```vb
set item rarity property of player's tool to "uncommon"
set {_rarity} to item rarity property of player's tool
if item rarity property of player's tool = "epic":
```

## unbreakable:
- **Description**: Represents if the item is unbreakable.
- **Return Type**: boolean (yes/no)
- **Change Modes**: set
- **Since**: INSERT VERSION
- **Examples**: 
```vb
set unbreakable property of player's tool to true
set unbreakable property of player's tool to false
```



