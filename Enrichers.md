The A5E system provides the following custom enrichers, documented below.

## Using Enrichers
All enrichers share the same format.

**Format:** `@Name[value|key:value|flag]{Label}`

- The first part is the main value of the enricher, such as the ability of a save.
- Any further options are separated by `|`.
- The `{Label}` sets the text of the link and is optional. `@Ref` does not take a label.
- To use `|`, `,`, `!`, `[` or `]` as part of a value, put a `\` in front of it.
- An enricher that can't be read shows as **Invalid Enricher**. Hover over it to see why.

### Who uses the enricher
Clicking a check or save applies it to the first of the following that is available:

1. The actor whose sheet the link is on, if you own it (checks, death saves and concentration saves only).
2. Your selected tokens.
3. Your assigned character.

Conditions use your selected tokens, then your assigned character. Damage and emanation areas use the actor that owns the text first.

### Held Keys
The following keys can be held while clicking a check or save.

| Key        | Description            |
|---         |---                     |
| Shift      | Roll with advantage.   |
| Ctrl / Cmd | Roll with disadvantage.|
| Alt        | Skip the roll dialog. This is reversed by the system setting that reverses the Alt key. |

### Sharing to chat
The GM and the owners of a document have a chat button next to each enricher, which posts that enricher to chat for others to click.

### Old format
The old `[[/name key="value"]]` format still works for the check, save, condition and ref enrichers, so existing descriptions do not need to be changed. New enrichers only support the `@Name[...]` format.


## Area
The area enricher can be used to place an area on the scene.

**Format:** `@Area[shape|size:value]`

| Arg Name | Type   | Description                                                                           | Required                  |
|---       |---     |--                                                                                     |---                        |
| shape    | String | `circle`, `cone`, `cube`, `cylinder`, `emanation`, `line`, `sphere`, `square`, `wall`. | Yes                       |
| size     | Number | The size of the area in feet.                                                         | Yes                       |
| width    | Number | The width in feet. Only for lines and walls. Lines default to 5.                      | Only for walls.           |
| height   | Number | The height in feet. Only for cylinders and walls.                                     | No                        |

An emanation is attached to a token. Other shapes are placed by you on the scene. Placing an area requires permission to create regions.

### Examples
- 30 foot cone: `@Area[cone|size:30]`
- 60 foot line, 10 feet wide: `@Area[line|size:60|width:10]`
- 20 foot radius cylinder, 40 feet high: `@Area[cylinder|size:20|height:40]`
- 10 foot emanation with a label: `@Area[emanation|size:10]{Aura of Courage}`

## Browser
The browser enricher opens the Compendium Browser with filters already set.

**Format:** `@Browser[tab|filter:value]{Label}`

| Arg Name    | Type   | Description                                                                 | Required |
|---          |---     |--                                                                           |---       |
| tab         | String | The tab to open. See below.                                                 | Yes      |
| search      | String | Text to put in the search box.                                              | No       |
| description | Flag   | Also search descriptions.                                                   | No       |
| *filter*    | String | A filter and its values, separated by `,`. Put `!` in front to exclude one. | No       |

**Tabs:** `archetype`, `background`, `class`, `culture`, `destiny`, `feature`, `hacking`, `heritage`, `interaction`, `maneuver`, `monsterFeature`, `npc`, `object`, `spell`, `vehicle`

**Filters:** `asi`, `class`, `classes`, `components`, `creatureSize`, `creatureTypes`, `experienceType`, `featClasses`, `featType`, `featureType`, `followerType`, `interactionType`, `maneuverDegrees`, `maneuverTraditions`, `miscellaneous`, `objectType`, `primarySpellSchools`, `rarity`, `secondarySpellSchools`, `size`, `source`, `spellLevels`, `spellLists`, `synergy`, `terrain`

- The filters `cr`, `diceCost` and `exertion` take a range, such as `cr:1..5`.
- By default an item matches any of the values. Add `filterMode:and` (e.g. `spellListsMode:and`) to require all of them, or `filterExcludeMode:and` for excluded values.

The easiest way to write one is to set the filters you want in the Compendium Browser and use its copy button, which copies the enricher for you.

### Examples
- Open the spell tab: `@Browser[spell]`
- 1st level ritual spells: `@Browser[spell|spellLevels:1|miscellaneous:ritual]{1st-level Ritual Spells}`
- Ranger knacks: `@Browser[feature|classes:ranger|featureType:knack]{Exploration Knacks}`
- Creatures of CR 1 to 5: `@Browser[npc|cr:1..5]`

## Check
The check enricher can be used to prompt a user to make an ability or skill check.

**Format:** `@Check[value|key:value]`
The value is either an ability or a skill, written as its 3-letter abbreviation or full name.

| Arg Name        | Type             | Description                                                           | Required |
|---              |---               |--                                                                     |---       |
| value           | String           | The ability or skill to check.                                        | Yes      |
| ability         | String           | The ability to use for a skill check.                                 | No       |
| dc              | Number, Formula  | The DC to succeed on the roll. Also takes `spell` or `maneuver`.      | No       |
| showDC          | `all`, `gm`      | Who sees the DC. By default the GM and the owners of the text see it. | No       |
| expertiseDice   | Number           | Expertise Dice to add to the roll.                                    | No       |
| rollMode        | -1, 0, 1         | The initial roll mode of the roll.                                    | No       |
| minRoll         | Number           | The minimum roll. Skill checks only.                                  | No       |
| situationalMods | String           | Situational modifiers to add to the roll.                             | No       |
| skipRollDialog  | Flag             | Skip the roll dialog.                                                 | No       |
| visibilityMode  | String           | Sets the visibility mode of the resulting chat card.                  | No       |

### Examples
- Roll strength check: `@Check[str]`
- Roll acrobatics check: `@Check[acr]` or `@Check[acrobatics]`
- Roll acrobatics check with wisdom: `@Check[acr|ability:wis]`
- Roll wisdom check with dc 12: `@Check[wis|dc:12]`
- Roll arcana check against the actor's spell DC, shown to everyone: `@Check[arc|dc:spell|showDC:all]`
- Roll with a DC formula and a label: `@Check[ath|dc:8 + @prof]{Break free}`

## Choose
The choose enricher picks one of several options at random and posts it to chat.

**Format:** `@Choose[option|option[weight]]{Label}`

| Arg Name | Type   | Description                                                                             | Required           |
|---       |---     |--                                                                                       |---                 |
| option   | String | A piece of text, or `uuid:` followed by the UUID of a document to link to.              | At least two.      |
| weight   | Number | A whole number in brackets after an option. An option of weight 2 is twice as likely. | No. Defaults to 1. |

### Examples
- Pick a colour: `@Choose[Red|Green|Blue]`
- Weighted treasure: `@Choose[Gold[3]|Gem[1]]{Roll for treasure}`
- Pick a document: `@Choose[uuid:<UUID of an item>|uuid:<UUID of another item>]{Random item}`

## Condition
The condition enricher provides a handy link to a status condition. Hover over it to read the condition. Clicking it applies the condition to the selected actor, or removes it if they already have it.

**Format:** `@Condition[id]`

| Arg Name | Type   | Description               | Required |
|---       |---     |--                         |---       |
| id       | String | The ID for the condition. | Yes      |

**IDs:** `blinded`, `bloodied`, `charmed`, `concentration`, `confused`, `corruption`, `dazzled`, `dead`, `deafened`, `doomed`, `encumbered`, `enervated`, `fatigue`, `fixated`, `frightened`, `grappled`, `hungover`, `incapacitated`, `inebriated`, `invisible`, `paralyzed`, `petrified`, `poisoned`, `prone`, `rattled`, `restrained`, `slowed`, `strife`, `stunned`, `unconscious`

`strife` is not available when the system is set to replace fatigue and strife.

### Examples
- Blinded condition: `@Condition[blinded]`
- With a label: `@Condition[prone]{knocked over}`

## Damage
The damage enricher rolls damage or healing. The result is posted to chat with buttons to apply it.

**Format:** `@Damage[formula[type]]`

| Arg Name | Type    | Description                                          | Required |
|---       |---      |--                                                    |---       |
| formula  | Formula | The roll. It can use actor values, such as `@prof`.  | Yes      |
| type     | String  | A damage type or healing type, in brackets.          | No       |

**Damage types:** `acid`, `bludgeoning`, `cold`, `fire`, `force`, `lightning`, `necrotic`, `piercing`, `poison`, `psychic`, `radiant`, `slashing`, `thunder`

**Healing types:** `healing`, `temporaryHealing`

Join parts of different types with `+`. Once one part has a type, every part needs one.

### Examples
- Fire damage: `@Damage[2d6[fire]]`
- Two damage types: `@Damage[2d6[fire] + 1d8[cold]]`
- Untyped damage: `@Damage[1d10]`
- Damage using proficiency: `@Damage[1d8 + @prof[radiant]]`
- Healing: `@Damage[2d4 + 2[healing]]{Regain hit points}`

## Ref
The ref enricher provides the ability to insert the value of a certain document property in a description.

**Format:** `@Ref[property]`
The property starts with either `item` or `actor`.

### Examples
- Item name: `@Ref[item.name]`
- Actor name: `@Ref[actor.name]`
- Item weight: `@Ref[item.system.weight]`
- Actor Prof: `@Ref[actor.system.attributes.prof]`

## Save
The save enricher can be used to prompt a user to make a saving throw.

**Format:** `@Save[value|key:value]`
The value is an ability (3-letter abbreviation or full name), `death` or `concentration`.

| Arg Name        | Type            | Description                                                           | Required |
|---              |---              |--                                                                     |---       |
| value           | String          | The type of save.                                                     | Yes      |
| dc              | Number, Formula | The DC to succeed on the roll. Also takes `spell` or `maneuver`.      | No       |
| showDC          | `all`, `gm`     | Who sees the DC. By default the GM and the owners of the text see it. | No       |
| expertiseDice   | Number          | Expertise Dice to add to the roll.                                    | No       |
| rollMode        | -1, 0, 1        | The initial roll mode of the roll.                                    | No       |
| situationalMods | String          | Situational modifiers to add to the roll.                             | No       |
| skipRollDialog  | Flag            | Skip the roll dialog.                                                 | No       |
| visibilityMode  | String          | Sets the visibility mode of the resulting chat card.                  | No       |

Ability saves are made by your selected tokens or assigned character, not by the actor whose sheet the link is on.

### Examples
- Roll strength save: `@Save[str]`
- Roll death save: `@Save[death]`
- Roll concentration save: `@Save[concentration]`
- Roll wisdom save with dc 15: `@Save[wis|dc:15]`
- Roll dexterity save against the actor's maneuver DC: `@Save[dex|dc:maneuver]`
