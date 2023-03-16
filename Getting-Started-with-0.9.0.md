> This is a WIP document, and some details may differ from the current `0.9.0` due to last minute changes in the testing releases.

`0.9.0` is a major update to the system which has been rewritten from the ground up. Along the way, we've added a bunch of new features, and some things are now a little different to how they were before. This page should help to familiarise you with the new system version.

# Character Sheets

Let's begin with the shiny new `0.9.0` character sheets. You can see an example of one of those below.

<img width="756" alt="image" src="https://user-images.githubusercontent.com/33249712/225210108-0f3a11bf-9856-4a88-9d9c-28304f70134e.png">

## The Sheet Lock

The sheet above is in its "locked" mode, which prevents accidental editing. The padlock in the top right indicates the current sheet mode: red for locked, green for unlocked. You can toggle the sheet's lock state by clicking this icon.

When unlocked, the sheet above looks like this:

<img width="755" alt="image" src="https://user-images.githubusercontent.com/33249712/225210515-d2be1dd8-30f3-43af-bb38-e7a56ad6ae8e.png">

As you can see, there are now lots of configuration buttons, and certain sections on the left hand side have become visible, such as the condition immunities and damage resistances sections. Empty sections in this sidebar are hidden when the sheet is locked to reduce clutter.

Clicking any of the cog icons on the sheet will open a configuration window which will live update the sheet as you make changes.

<img width="635" alt="image" src="https://user-images.githubusercontent.com/33249712/225211437-06513415-1452-4da3-94f6-ccc45550665e.png">

## Senses and Movement

There have been some changes to the special senses and movement configuration since `0.8.x`. Specifically, you can now select units for any distances. _Unlimited_ is also an option for sense data to provide support for elven paragon features.

<img width="446" alt="image" src="https://user-images.githubusercontent.com/33249712/225211631-c140c510-b4b6-4f76-a621-a64bb0151fc2.png">

## The Favourites Section

The favourites section was added in `0.8`, but it's worth going over for those of you that are new to the system. The favourites section provides quick access to commonly used features on any kind of actor and can be found on the Core sheet tab.

<img width="546" alt="image" src="https://user-images.githubusercontent.com/33249712/225212262-1914440b-03bf-4e00-a5b3-dca2c6ed0ec7.png">

You can mark a feature as a favourite by clicking the little star next to an `Item` (feature, spell, and so on) on the other sheet tabs:

<img width="589" alt="image" src="https://user-images.githubusercontent.com/33249712/225212558-1836fabe-c985-4777-bb6e-c6e31d0b06c2.png">

## Resources

Resources are also not a new feature, but they're now an optional feature. The resources section allows you to set up arbitrary resource counters to help track your actor's resources.

<img width="550" alt="image" src="https://user-images.githubusercontent.com/33249712/225212899-8458f5c8-2349-4bdc-a69e-03dc8afbb029.png">

By default, this is turned off for NPC sheets to provide more room for the favourites section. You can turn the resources section on or off in the settings tab of any actor sheet. This setting is configured on an actor by actor basis.

<img width="545" alt="image" src="https://user-images.githubusercontent.com/33249712/225213100-1d590534-fb35-4613-8d7d-2486e79102e7.png">

## Skills

The skills tab contains all of your actor's skills and provides a summary of any skill specialties or expertise dice. You can configure these details when the sheet is in edit mode.

<img width="549" alt="image" src="https://user-images.githubusercontent.com/33249712/225213572-87e0c15f-645f-4c8e-9f39-d63dd3ce77c3.png">

The number on the left of the skill indicates your skill modifier. By default, this doesn't include an ability score modifier for PCs, as skills in Level Up are not tied to any particular ability score. You can configure the bonus to include the default 5e ability score bonus in the settings tab.

<img width="529" alt="image" src="https://user-images.githubusercontent.com/33249712/225214182-f866e88a-ae3c-4bf9-b6f3-c41ef6b86b8f.png">

With this setting on, our Black Dragon's skills now look like this:

<img width="556" alt="image" src="https://user-images.githubusercontent.com/33249712/225214386-83cab349-8403-466c-be94-43f028948a55.png">

You can also now configure an actor to use the Jack of All Trades feature by going to the settings tab of the sheet. You're welcome, bards ❤️ 

<img width="521" alt="image" src="https://user-images.githubusercontent.com/33249712/225215362-2050337d-5f90-4bde-9114-3b729678219e.png">

To roll a skill check, just click the circle containing the number.

## Inventory

The inventory tab is where all physical items live on your sheet, whether it's swords, spell books, or the key to unlocking a demon's prison.

### Adding Items to your Inventory

The recommended way to add items to your inventory is to simply drag them from the system compendia. The Level Up system includes a huge number of pre-configured content for you to use. You can find all of that in the compendium tab on the far right of the Foundry interface.

<img width="314" alt="image" src="https://user-images.githubusercontent.com/33249712/225217570-89dfbbcd-fec4-452c-b36e-2adf1673aeec.png">

Sometimes, though, you want to make something a little special, or you want to create an item from scratch. You can do this either in the Foundry sidebar or by clicking the "+" icon on the inventory tab. The features, maneuvers, and spells tabs all have a similar button for adding Items of those types.

<img width="545" alt="image" src="https://user-images.githubusercontent.com/33249712/225217501-4cd55a3a-62de-47f2-99b1-36e47a9b1f97.png">

### Keeping your Inventory Organised

Items on the various tabs are now organised into subsections to make organisation easier.

<img width="545" alt="image" src="https://user-images.githubusercontent.com/33249712/225217976-074dcc6a-6b71-412e-a9ea-993e908f5b2e.png">

The Level Up system also offers a suite of filters and a search bar for situations where your inventory or feature list is getting particularly long:

<img width="544" alt="image" src="https://user-images.githubusercontent.com/33249712/225218101-252c4384-e82b-4a1c-acf9-d0094b326421.png">

### Encumbrance and Other Inventory Tracking Features

At the bottom of the inventory section, you can mark how many object you're attuned to, your current supply of... supply, a summary of your hard earned cash, and also information on the total weight being carried by the character.

<img width="557" alt="image" src="https://user-images.githubusercontent.com/33249712/225215161-e56e07b7-9f58-4600-b882-6fc8bdb28b04.png">

You can configure this encumbrance calculation in several ways with settings.

<img width="522" alt="image" src="https://user-images.githubusercontent.com/33249712/225216203-4b3cdecc-d4a4-4efd-97d8-c9fcd37daa2c.png">

Firstly, you can turn off weight tracking entirely. If you uncheck the "Track Inventory Weight", the encumbrance display will be completely removed from the sheet, and the other settings will also be hidden.

Secondly, you can double your carrying capacity. This is for characters with features like Powerful Build which lets them count as Large creatures for certain calculations.

Finally, you can choose whether or not to include the weight of all your sweet, sweet gold in any weight calculations.

## Other Settings

A few other sheet settings are provided in `0.9.0` to customise your experience. The first is Halfling Luck automation. If you have the Halfling Luck feature, and you plan to use it to its fullest effect, turning this feature on will automatically reroll 1s for you in all situations the feature allows.

<img width="520" alt="image" src="https://user-images.githubusercontent.com/33249712/225218456-c3262169-2ffb-456d-bb0a-5617e7b5495e.png">

The final two features provide the ability to hide certain portions of the sheet, specifically the maneuver and spellcasting tabs. All actors get access to basic maneuvers in Level Up, so the maneuver tab is likely something you'll only turn off if you're playing a 5e game using the system. The spells tab, however, is something that many characters don't need at all, and turning it off can reduce sheet clutter.

By default, all sheets tabs are visible.

<img width="524" alt="image" src="https://user-images.githubusercontent.com/33249712/225218702-33801282-cc5f-4006-814d-f224f64697fa.png">

# Item Sheets

This section will cover the new item sheets. There are quite a few different item types in the `a5e` system, and some of these are new, like the `Background`, `Culture`, and `Destiny` types. Item types for heritages and classes are coming soon!

## Objects

Objects are physical objects that go into an actor's inventory. Cold weather gear, for example:

<img width="555" alt="image" src="https://user-images.githubusercontent.com/33249712/225220622-ea10ee26-b627-4c4b-a312-cd31f7a99f65.png">

Objects have a few special pieces of configuration, because they can be broken, and their true nature can be hidden from players

### Broken and Unidentified Objects

Objects can be marked as broken by clicking the little broken heart icon (we wanted a broken glass icon, but premium icons are expensive).

<img width="376" alt="image" src="https://user-images.githubusercontent.com/33249712/225220871-fffdc805-ca52-47d0-bc27-ed541ad5549d.png">

Objects can also be marked as unidentified by clicking the question mark icon.

<img width="365" alt="image" src="https://user-images.githubusercontent.com/33249712/225221018-30460ac4-f14a-44d2-8de6-a62f2985bf7f.png">

If an item is unidentified, players won't be able to see the item's configuration, and they also won't be able to see the description field for the item. Instead, they'll be presented with the contents of the "unidentified description" tab. Unfortunately, you'll still have to manually change the item's name for the time being. We're working on providing a way to provide a fake name for the item as well.

## GM Notes

In addition to providing a special description for unidentified objects, there's also a tab for writing secret GM notes, which are completely inaccessible to players. This is a great place to write information on curses or to write in any lore you want to keep handy but away from your players.

This tab is provided for all items, but it's probably most useful for objects.

## Item Properties

The properties tab contains the majority of the configuration for an object or other Item type. For objects, it contains things like the object's type, its weight, cost, whether it requires attunement, and so on. This is also the place to note any special material properties the object has.

<img width="588" alt="image" src="https://user-images.githubusercontent.com/33249712/225223089-3a9fce04-ad8c-4fea-90f2-da7799bb19c8.png"> 

For features, it's where you configure the feature type:

<img width="555" alt="image" src="https://user-images.githubusercontent.com/33249712/225224170-4cc44dd4-aa3d-44ed-a9f9-b00bacfe7cd7.png">

## Actions

Actions are a brand new feature to `0.9.0` and represent different ways to activate a given Item. Each action can have unique configuration, and the action config panel is where you'll define the meat of the mechanical config for your Items.

Below you'll find a Fireball example, which has just one action: cast spell.

<img width="1139" alt="image" src="https://user-images.githubusercontent.com/33249712/225225464-4858749e-78fa-4220-a291-52a2b64a17ee.png">

### Description

Actions have their own description section, and you can choose whether to display the original item description, the action description, or both when using a particular action. You can also choose to output no description at all. It's completely up to you.

### Activation

The activation tab contains configuration for the activation cost / casting time of the action, as well as information about its duration.

<img width="554" alt="image" src="https://user-images.githubusercontent.com/33249712/225226021-0512a02f-ad4d-466c-be12-d7a0495b459e.png">

### Targeting

The targeting tab contains configuration for the range (or ranges), area of effect, and targets of the action. Note that you can choose to place multiple templates when an action is used by setting a template quantity.

<img width="556" alt="image" src="https://user-images.githubusercontent.com/33249712/225226983-3deac71d-fa1b-4ebe-bae1-f0359d8eefc5.png">

### Rolls

The rolls tab is where you define all of the rolls to be made as part of the action. You can add as many rolls as you like here, but only one attack roll can be configured.

You can add new rolls by pressing the "+" icon at the bottom of the window.

<img width="555" alt="image" src="https://user-images.githubusercontent.com/33249712/225227337-281fe732-8b69-449b-bf18-011f00560bcc.png">

Different roll types have different pieces of configuration, but this is generally pretty straightforward. For damage rolls, you can set a damage formula, a damage type, whether this damage should be doubled on a critical hit, and whether to automatically select this damage source in the roll dialog. All rolls can be turned on or off at roll time when activating the action.

<img width="539" alt="image" src="https://user-images.githubusercontent.com/33249712/225227747-7bbb7b56-b836-4013-a4b2-2754dd1a3781.png">

You can also provide a label for your damage rolls to make them easier to tell apart in the roll dialog.

### Prompts

Each prompt creates a button in the chat card that prompts others to make some kind of roll. This might be a saving throw, some kind of check, or just an arbitrary dice formula. The latter might be used for something like Mirror Image or Bless, for example.

You can set as many prompts as you like for a given action, and you can create new prompts using the "+" icon at the bottom of the tab.

Each prompt type has its own configuration. The configuration for a saving throw looks like this:

<img width="555" alt="image" src="https://user-images.githubusercontent.com/33249712/225228457-109a8b0f-4d26-4034-805d-d3d0c4034554.png">

Just like with rolls, prompts can be turned on and off at roll time, but you can choose which prompts are selected by default using the checkbox at the bottom of each prompt configuration box.