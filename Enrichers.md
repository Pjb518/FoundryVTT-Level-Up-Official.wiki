The A5E system provides the following custom enrichers, documented below.


## Check
The check enricher can be used to prompt a user to make an ability or skill check.

**Format:** `[[/check arg="argValue"]]`
This enricher requires either the `ability` or `skill` argument.

| Arg Name        | Type     | Description                                          | Required                    |
|---              |---       |--                                                    |---                          |
| ability         | String   | 3-letter abbreviation of the ability.                | Only if skill is not set.   |
| skill           | String   | 3-letter abbreviation of the skill.                  | Only if ability is not set. |
| dc              | Number   | The DC to succeed on the roll.                       | No                          |
| expertiseDice   | Number   | Expertise Dice to add to the roll.                   | No                          |
| rollMode        | -1, 0, 1 | The initial roll mode of the roll.                   | No                          |
| skillRollDialog | Boolean  | Skip the roll dialog.                                | No                          |
| visibilityMode  | String   | Sets the visibility mode of the resulting chat card. | No                          |

### Examples
- Roll strength check: `[[/check ability="str"]]`
- Roll acrobatics check: `[[/check skill="str"]]`
- Roll acrobatics check with wisdom: `[[/check skill="str" ability="wis"]]`
- Roll wisdom check with dc 12: `[[/check ability="wis" dc="12"]]`

## Condition
- The condition enricher provides a handy link to a status condition. Clicking it applies the condition to the selected actor.

**Format:** `[[/condition arg="argValue"]]`

| Arg Name   | Type     | Description               | Required  |
|---         |---       |--                         |---        |
| id         | String   | The ID for the condition. | Yes       |

### Examples
- Blinded condition - `[[/condition id="blinded"]]`

## Ref
- The ref enricher provides the ability to insert the value of a certain document property in a description.

**Format:** `[[/ref property]]`

### Examples
- Item name: `[[/ref item.name]]`
- Actor name: `[[/ref actor.name]]`
- Item weight:  `[[/ref item.system.weight]]`
- Actor Prof: `[[/ref actor.system.attributes.prof]]`

## Save
The save enricher can be used to prompt a user to make a saving throw.

**Format:** `[[/save arg="argValue"]]`

| Arg Name        | Type     | Description                                                  | Required                                |
|---              |---       |--                                                            |---                                      |
| ability         | String   | 3-letter abbreviation of the ability.                        | Only if saveType is not set to ability. |
| saveType        | 'ability', 'concentration', 'death | Type of save. Defaults to ability. | No.                                     |
| dc              | Number   | The DC to succeed on the roll.                               | No                                      |
| expertiseDice   | Number   | Expertise Dice to add to the roll.                           | No                                      |
| rollMode        | -1, 0, 1 | The initial roll mode of the roll.                           | No                                      |
| skillRollDialog | Boolean  | Skip the roll dialog.                                        | No                                      |
| visibilityMode  | String   | Sets the visibility mode of the resulting chat card.         | No                                      |

### Examples
- Roll strength save: `[[/save ability="str"]]`
- Roll death save: `[[/save saveType="death"]]`
- Roll concentration save: `[[/save ability="con" saveType="concentration"]]`
- Roll wisdom save with dc 15: `[[/save ability="wis" dc="15"]]`