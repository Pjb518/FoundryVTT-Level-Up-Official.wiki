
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
| actor            | Actor5e | Actor that the damage was dealt to.      |
| data             | Object  | Contains healing and hp information.     |
| data.prevHp      | Object  | Contains previous hp value and temp hp.  |
| data.healingData | Object  | Contains amount healed for and options passed to the function.|


<br />

### `a5e.rollAbilityCheck`
Fired after an ability check has been rolled.
| Name    | Type    | Description                         |
|---      |---      |--                                   |
| actor   | Actor5e | Actor that the damage was dealt to. |
| options | Object  | Contains value for previous temp hp and previous hp|
| damage  | Number  | Amount of damage taken              |
