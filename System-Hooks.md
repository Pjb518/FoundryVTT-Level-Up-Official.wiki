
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

### `a5e.rollAbilityCheck`
Fired after an ability check has been rolled.
| Name             | Type    | Description                                           |
|---               |---      |--                                                     |
| actor            | Actor5e | Actor that rolled the check.                          |
| data             | Object  | Contains ability data.                                |
| roll             | D20Roll | The resulting roll of the ability Check.              |
| data.abilityKey  | String  | The id of the ability that was rolled.                |
| data.rollFormual | String  | The roll formula that was used to construct the roll. |

