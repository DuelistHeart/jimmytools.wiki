# Features
## BINGO
### Description
JimmyUtils has support for playing the Snake Eyes Bingo from within Minecraft. To open the Bingo screen, press B (The keybind can be changed in Controls).
### Generating Cards
Once the Bingo screen is opened, there are four buttons. 
* One for clearing marks, which will clear all marks from the Bingo card. 
* One for generating cards, which will generate one Bingo card and display it on the screen.
* One for resetting cards, which will throw your current cards away.
* One for displaying the item list, which is useful for connecting an item to an image.
By default, you can generate a maximum of 3 cards. This value can be lowered in the mod configuration (M button), although currently has a hard limit of 3 cards.
### Playing Bingo
Once you have your cards generated, then you are able to begin playing Bingo! you can make marks on the card by clicking on where you wish to place it. Once you believe you have Bingo, you can press F2 to take a screenshot and post it in the Discord. If you did not get Bingo, and want to clear your cards, clicking the "Clear Marks" button will clear all marks from the cards.

## Bag Hotkeys
### Description
Set to the arrow keys by default, JimmyUtils has support for opening the new inventory bags via keybinds. All keybindings related to this can be modified in the Controls menu.

## Transformations
### Description
This feature was the first one created for this mod. I created it at first to help with Maki's transformations, since it didnt feel right that Maki would transform back into her regular casual outfit every time, even when she was wearing a different outfit pre-transformation (and keeping track manually got hard). So, this feature was created! This feature adds a keybind to transform a character from one, regular, skin to one, constant, skin.
### Regular/Pre-transform Skin
This is the skin that is saved before the transformation happens. Although it can be set manually in the mod configuration, it is meant to be set by the mod whenever a transformation happens. Once the transformation is toggled off, the skin will revert back to this skin.
### Constant/Transformation Skin
This is the skin that is used for the transformation. For this feature to work, this value must be set manually within the mod configuration. Once the transform keybind is pressed, then the characters skin will change into the one supplied in the configuration.

## ChatUtils
### Description
These are various features that were implemented as quality of life changes, such as having a record of what skills were leveled up when.

### LevelUp Messages
Whenever a skill is leveled up, a message will be displayed in the Minecraft chat that will show which skill was upgraded, as well as the level it was upgraded to.

### Startup Commands
These are a set of commands that are executed immediately upon joining the server. Currently, only /names is supported.