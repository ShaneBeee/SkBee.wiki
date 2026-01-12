For more general information, please see [**Dialog**](https://minecraft.wiki/w/Dialog) on McWiki.

> [!CAUTION]
This page is a work in progress.

# Table Of Contents:
- [**Dialog Types and Entries**](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#dialog-types-and-entries)
- [**Body Format**](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#body-format)
- [**Input Control**](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#input-control)
- [**Action Format**](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#action-format)
- [**Examples**](https://github.com/ShaneBeee/SkriptSnippets/tree/master/snippets/dialog)


# Dialog Types and Entries:
There are 5 types of dialogs in Minecraft:
- server links (not covered in SkBee)
- notice
- confirmation
- multi_action
- dialog_list

## Common Entries:
Each dialog has a bunch of different entries (referred to as "fields" in Minecraft) that allow you to setup/control the dialog.  
These entires are common and can be used in all of the dialogs.

- `title` = Screen title. Should be always visible on screen, no matter the specific type (Can use a string or text component/mini message).
- `external_title` = Name to be used for a button leading to this dialog (for example, on the [pause menu](https://minecraft.wiki/w/Pause_menu)), optional. If not present, title will be used instead. (Can use a string or text component/mini message)
- `body` = Optional section of body elements or a single body element. See [**Body Format**](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#body-format)
- `inputs` = Optional section of input controls. See INCLUDE LINK HERE!!!
- `can_close_with_escape` = Can dialog be dismissed with Escape key. Defaults to true.
- `after_action` = An additional operation performed on the dialog after click or submit actions (accepts a string). 
Choices are:
  - "close" = Closes the dialog and returns to the previous non-dialog screen (if any).
  - "none" = Does nothing, i.e. keeps the current dialog screen open.
  - "wait_for_response " = Replace the current dialog with a "Waiting for Response" screen.

## Notice:
A dialog screen with a single action button in footer, specified by an action button.   
By default, the exit action (which returns the player back to gameplay) is the same as the action button.

### Syntax: 
Dynamic = `open [new] notice dialog to %players%:`
### Entries:
- `action` = Click action. Defaults to button with `gui.ok` label and no action or tooltip.   
This is a section where you'll use an [**aAction Format Section**](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#action-format) to add your action[s].

## Confirmation:
A dialog screen with two action buttons in footer, specified by a YES and NO set of action buttons.  
By default, the exit action is the no button.

### Syntax:
Dynamic = `open [new] confirmation dialog to %players%:`
### Entries:
- `actions` = Same as Notice above, but you must include 2 actions in this section.   
The first is used for your "YES" action and the second used for your "NO" action.  
Accepts [**Action Format Sections**](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#action-format)

## Multi Action:
A dialog screen with a scrollable list of action buttons arranged in columns.   
If an exit_action is present, a button for it will appear in the footer, otherwise the footer is not present.   
exit_action is also used for the Escape action.
### Syntax: 
Dynamic = `open [new] multi action dialog to %players%:`
### Entries:
- `actions` = Similar to above, but you can include as many [action buttons](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#action-format) in this section as you want.
- `columns` = Positive integer describing number of columns. Defaults to 2. [Optional]
- `exit_action` = Action for leaving the dialog. Same as action sections but will only accept one action. [Optional]

## Dialog List:
A dialog screen with scrollable list of buttons leading directly to other dialogs, arranged in columns.   
Titles of those buttons will be taken from `external_title` fields of targeted dialogs.   
If `exit_action` is present, a button for it will appear in the footer, otherwise the footer is not present.   
`exit_action` is also used for the Escape action.
### Syntax: 
Dynamic = `open [new] dialog list dialog to %players%:`
### Entries:
- `dialogs` = A list of strings of previously defined dialogs.   
Will accept the ID of the other dialogs, whether registered by you or from datapacks.
- `exit_action` = Action for leaving the dialog. Same as action sections but will only accept one action. [Optional]
- `columns` = Positive integer describing number of columns. Defaults to 2. [Optional]
- `button_width` = Integer value between 1 and 1024 — Width of the button. Defaults to 150.

# Body Format:
All dialogs have a list of body elements describing contents between title and actions or inputs.

## Plain Message:
A body element that takes in a string or text component.  
In SkBee this is created by a section which will be used in the `body` section of a dialog.  
### Syntax:  
- `add (text|plain message) body:`
### Entries:
- `contents` = A string or text component which supports multi lines.
- `width` = Integer value between 1 and 1024 — Maximum width of message. Defaults to 200.

## Item:
An item with optional description.   
It appears like it is in the inventory slot when the mouse hovers over the item.   
The size does not scale even if width and height are set to other values than the default (wtf is the point of this then??).   
If the description is present, then it appears next to the right side of the item.
### Syntax:
- `add item body:`
### Entries:
- `item` = Takes in a single ItemStack/ItemType.
- `description` = A section that accepts a [plain message](https://github.com/ShaneBeee/SkBee/wiki/Dialogs#plain-message) section to describe the item.
- `show_decoration` = If true, count and damage bar will be rendered over the item. Defaults to true. [Optional]
- `show_tooltip` = If true, item tooltip will show up when item is hovered. Defaults to true. [Optional]
- `width` = Integer value between 1 and 256 — Horizontal size of element. Defaults to 16. [Optional]
- `height` = Integer value between 1 and 256 — Vertical size of element. Defaults to 16. [Optional]


# Input Control:
Input controls are used to receive certain information from the players.   
These informations can be used with the associated key tag, for example, when an action button is clicked, the key can be used to reference information stored on that input control, either when running a command with [macro](https://minecraft.wiki/w/Macro) substitution, or a custom NBT tag sent to the server.

## Common Entries:
These entries are common to all input types.  
- `key` = String identifier of value used when submitting data, must be a valid template argument (letters, digits and _).
- `label` = A string/text component to be displayed to the left of the input.

## Text Input:
A basic, single line, text input.
- `width` = Integer value between 1 and 1024 — The width of the input. Defaults to 200. [Optional]
- `label_visible` = Controls if the label is visible. Defaults to true. [Optional]
- `initial` = The initial string value of the text input. [Optional]
- `max_length` = Maximum length of input. Defaults to 32. [Optional]
- The next two represent `multiline` and if used, must be used together.  
If present, allows users to input multiple lines, optional object with entries:
  - `multiline_max_lines` = Positive integer. If present, limits maximum lines.
  - `multiline_height` = Integer value between 1 and 512 — Height of input.

## Boolean Input:
A simple checkbox.
- `initial` = The initial boolean value of the checkbox. Defaults to false (unchecked).
- `on_true` = The string value to send when true. Defaults to "true".
- `on_false` = The string value to send when false. Defaults to "false".

## Single Option Input:
A preset option selection.  
It will be present as a button, each time you click the button the text in it will cycle through.
- `label_visible` = Controls if the label is visible. Defaults to true.
- `width` = Integer value between 1 and 1024 — The width of the input. Defaults to 200.
- `options` = A section for adding options.
### Options:
#### Syntax:
`add options entry:`
#### Entries:
- `display` = A string/text component for what is displayed as the option.
- `initial` = Only one option can have this set to true. If true, the option chosen will be the initial one. Defaults to the first option being true, and all others false.

## Number Range Input:
A number slider.
- `label_format` = A translation key to be used for building label (first argument is contents of label field, second argument is current value). 
Defaults to "options.generic_value".
- `width` = Integer value between 1 and 1024 — The width of the input. Defaults to 200. [Optional]
- `start` = The minimum number of the slider.
- `end` = The maximum number of the slider.
- `step` = Step size (If present, only values of initial+<anyinteger>*step will be allowed. If absent, any value from the range is allowed). [Optional]
- `initial` = The initial increment value of the slider. Defaults to the middle of the range. [Optional]

# Action Format:
## Static Action Types:
Static actions are actions that don't depend on the value of an input field.  
The static actions use [**Click Events**](https://skripthub.net/docs/?id=10770) from SkBee.  
See [**Static Action Types**](https://minecraft.wiki/w/Dialog#Static_action_types) on McWiki for further details.

### Syntax:
`add static action button:`
### Entries:
- `label` = String/text component labelled on the button.
- `tooltip` = String/text component to display when button is highlighted or hovered over. [Optional]
- `width` = Integer value between 1 and 1024 — Width of the button. Defaults to 150. [Optional]
- `action` = An action to perform when button is clicked. Accepts [**Click Events**](https://skripthub.net/docs/?id=10770).

## Dynamic Action Types:
Can be used in conjunction with input controls.  
See [**Dynamic Action Types**](https://minecraft.wiki/w/Dialog#Dynamic_action_types) on McWiki for further details.

### Dynamic Run Command:
This method will run a command template with your included macros.  
A macro is in the format `$(dialog_input_key)` that will take the keys from your inputs and apply them to your command.  
Ex: `/somecommand $(some_input_key) $(another_input_key)`

#### Syntax:
`add dynamic run command action button:`
#### Entries:
- `label` = String/text component labeled on the button.
- `tooltip` = String/text component to display when button is highlighted or hovered over. [Optional]
- `width` = Integer value between 1 and 1024 — Width of the button. Defaults to 150. [Optional]
- `template` = The command template including macros that will run when clicked.


### Dynamic Custom:
This method will build a `minecraft:custom` event using all input values.
All input contents will be sent together inside an NBT Compound Tag, with tag value of each input put under id from key field of that input.

There are two variations:

#### Dynamic Action Button:
The [Player Custom Click Event](https://skripthub.net/docs/?id=14207) will be called for this event, which allows you to retrieve the player/NBTCompound.    
The NBTCompound will contain your input keys/values.

#### Syntax:
`add dynamic action button:`
#### Entries:
- `label` = String/text component labeled on the button.
- `tooltip` = String/text component to display when button is highlighted or hovered over. [Optional]
- `width` = Integer value between 1 and 1024 — Width of the button. Defaults to 150. [Optional]
- `id` = The ID that will be referenced in the event. Accepts a string or [**NamespacedKey**](https://skripthub.net/docs/?id=10836) from SkBee.
- `additions` = Additional NBT data that will be sent to the event, this accepts an NBT Compound.

#### Dynamic Callback Button:
This variation includes a `trigger` section which will run code when the button is clicked. 

#### Syntax:
`add callback action button:`
#### Entries:
- `label` = String/text component labeled on the button.
- `tooltip` = String/text component to display when button is highlighted or hovered over. [Optional]
- `width` = Integer value between 1 and 1024 — Width of the button. Defaults to 150. [Optional]
- `trigger` = A section for code to run when the button is clicked.

#### Event-Values:
The `trigger` section is treated as an event and contains the following event-values:
- `event-nbt` = Returns NBT from the event (will contain data from inputs).
- `event-audience` = The audience represented in this event.
- `event-playerconnection` = The player connection represented in this event (Used if opening a dialog in the async player connection config evnet).
- `event-player` = The player represented in this event (Might be null if the player isn't available yet, such as in the async config event).
- `event-string` = The name of the player/player connection represented in this event (Useful if the player is null).
- `event-uuid` - The uuid of the player/player connection represented in this event.
