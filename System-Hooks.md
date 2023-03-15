
## Actor

### `a5e.actorDamaged`
Fired after damage has been applied to an actor.
| Name        | Type    | Description                              |
|---          |---      |--                                        |
| actor       | Actor5e | Actor that the damage was dealt to.      |
| data        | Object  | Contains information of damage and hp.   |
| data.prevHp | Object  | Contains previous hp value and temp hp.  |
| data.damage | Number  | Damage dealt to actor                    |

<br />

### `a5e.actorHealed`
Fired after healing has been applied to an actor.
| Name             | Type    | Description                              |
|---               |---      |--                                        |
| actor            | Actor5e | Actor that the healing was applied to.   |
| data             | Object  | Contains healing and hp information.     |
| data.prevHp      | Object  | Contains previous hp value and temp hp.  |
| data.healingData | Object  | Contains amount healed for and options passed to the function.|


<br />

### `a5e.inspirationGained`
Fired after inspiration has been gained.
| Name             | Type    | Description                              |
|---               |---      |--                                        |
| actor            | Actor5e | Actor that gained inspiration.           |


<br />

### `a5e.inspirationUsed`
Fired after inspiration has been used.
| Name             | Type    | Description                              |
|---               |---      |--                                        |
| actor            | Actor5e | Actor that used inspiration.             |


<br />

### `a5e.restCompleted`
Fired after a rest had been completed.
| Name                         | Type    | Description                                           |
|---                           |---      |--                                                     |
| actor                        | Actor5e | Actor that rested.                                    |
| data                         | Object  | Contains rest data.                                   |
| data.consumeSupply           | Boolean | If actor supply count was decreased or not.           |
| data.haven                   | Boolean | If the rest was in a haven or not.                    |
| data.restType                | String  | The type of rest completed. `Long` / `Short`          |
| data.restoreStrifeAndFatigue | Boolean | If strife and fatigue were restored or not.           |


<br />

### `a5e.rollAbilityCheck`
Fired after an ability check has been rolled.
| Name              | Type    | Description                                           |
|---                |---      |--                                                     |
| actor             | Actor5e | Actor that rolled the check.                          |
| data              | Object  | Contains ability data.                                |
| roll              | D20Roll | The resulting roll of the ability check.              |
| data.abilityKey   | String  | The id of the ability that was rolled.                |
| data.rollFormuala | String  | The roll formula that was used to construct the roll. |


<br />

### `a5e.rollDeathSavingThrow`
Fired after a death saving throw has been rolled.
| Name              | Type    | Description                                           |
|---                |---      |--                                                     |
| actor             | Actor5e | Actor that rolled the save.                           |
| data              | Object  | Contains saving throw data.                           |
| roll              | D20Roll | The resulting roll of the death saving throw.         |
| data.abilityKey   | String  | The id of the ability that was rolled.                |
| data.rollFormuala | String  | The roll formula that was used to construct the roll. |


<br />

### `a5e.rollHitDice`
Fired after a hit dice is rolled.
| Name             | Type    | Description                                           |
|---               |---      |--                                                     |
| actor            | Actor5e | Actor that rolled the hit die.                        |
| data             | Object  | Contains hit die data.                                |
| data.dieSize     | String  | The dice size that was rolled.                        |
| data.dieCount    | Number  | The remaining number of dieSize dice remaining.       |
| data.formula     | String  | The roll formula used to construct the roll.          |
| data.newHp       | Number  | The new current hp after healing from the hitDie.     |
| data.roll        | D20Roll | The resulting roll of the hit Die.                    |
| data.quantity    | Number  | The number of hitDie rolled.                          |


<br />

### `a5e.rollSavingThrow`
Fired after a saving throw has been rolled.
| Name              | Type    | Description                                           |
|---                |---      |--                                                     |
| actor             | Actor5e | Actor that rolled the save.                           |
| data              | Object  | Contains saving throw data.                           |
| roll              | D20Roll | The resulting roll of the saving throw.               |
| data.abilityKey   | String  | The id of the ability that was rolled.                |
| data.rollFormuala | String  | The roll formula that was used to construct the roll. |


<br />

### `a5e.rollSkillCheck`
Fired after a skill check has been rolled.
| Name              | Type    | Description                                           |
|---                |---      |--                                                     |
| actor             | Actor5e | Actor that rolled the check.                          |
| data              | Object  | Contains skill check data.                            |
| roll              | D20Roll | The resulting roll of the ability check.              |
| data.abilityKey   | String  | The id of the ability that was selected.              |
| data.skillKey     | String  | The id of the skill that was selected.                |
| data.rollFormuala | String  | The roll formula that was used to construct the roll. |

<br />

***

## Items

### `a5e.itemActivate` - Action Version
Fired after an item has been rolled.
| Name               | Type     | Description                                           |
|---                 |---       |--                                                     |
| item               | Item5e   | Item that got activated/rolled.                       |
| data               | Object   | Contains item roll data.                              |
| data.actionId      | String   | The id of the action that was rolled.                 |
| data.action        | Action5e | The action object of the action that was rolled.      |
| data.dialog        | Object   | Data that was selected when the item was rolled.      |
| data.options       | Object   | The options passed to the activateItem method.        |
| data.rolls         | Object   | Contains prepared rolls from rollTypes.               |
| data.validTemplate | Boolean  | If the item has a valid template or not.              |



<br />

### `a5e.itemActivate` - No Data Version
Fired after an item has been rolled. Action is only available if the action didn't have any useful data other than the description.
| Name               | Type     | Description                                           |
|---                 |---       |--                                                     |
| item               | Item5e   | Item that got activated/rolled.                       |
| data               | Object   | Contains item roll data.                              |
| data.action        | Action5e | The action object of the action that was rolled.      |



<br />
