---
agility: 1
ev: "12"
free_strike: 4
intuition: 0
keywords:
    - Animal
    - Goblin
level: 1
might: 2
movement: Climb
name: War Spider
organization: Elite
presence: -3
reason: -4
role: Mount
scc: mcdm.monsters.v1/monster.goblin.statblock/war-spider
size: "3"
speed: 7
stability: 2
stamina: "60"
type: statblock
---

|  Animal, Goblin   |           -           |      Level 1      |      Elite Mount      |        EV 12         |
|:-----------------:|:---------------------:|:-----------------:|:---------------------:|:--------------------:|
|   **3**<br>Size   |    **7**<br>Speed     | **60**<br>Stamina |  **2**<br>Stability   | **4**<br>Free Strike |
| **-**<br>Immunity | **Climb**<br>Movement |         -         | **-**<br>With Captain |  **-**<br>Weakness   |
|  **+2**<br>Might  |   **+1**<br>Agility   | **-4**<br>Reason  |  **0**<br>Intuition   |  **-3**<br>Presence  |

> 🗡 **Bite (Signature Ability)**
>
> | **Melee, Strike, Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|--------------------:|
> | **📏 Melee 1**            | **🎯 One creature** |
>
> **Power Roll + 2:**
>
> - **≤11:** 7 poison damage
> - **12-16:** 11 poison damage
> - **17+:** 14 poison damage; M < 2 [weakened](../../../condition/weakened.md) (save ends)
>
> **2 [Malice](../../../rule/monster/malice.md):** For any tier outcome, if the target has M < 3, they are [weakened](../../../condition/weakened.md) (save ends).

> 🗡 **Leg Blade**
>
> | **Melee, Strike, Weapon** |                 **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|--------------------------------:|
> | **📏 Melee 1**            | **🎯 Two creatures or objects** |
>
> **Power Roll + 2:**
>
> - **≤11:** 6 damage
> - **12-16:** 9 damage
> - **17+:** 12 damage

> 👤 **Trample (5 [Malice](../../../rule/monster/malice.md))**
>
> | **-** | **[Main action](../../../rule/combat/turn.md)** |
> | --- | ---:|
> | **📏 Self** | **🎯 Self** |
>
> **Effect:** The spider [shifts](../../../movement/shifting.md) up to their speed and uses Leg Blade against each creature who comes [adjacent](../../../rule/combat/adjacent.md) to them during the shift. The spider makes one power roll against all targets.

> 🔳 **Web**
>
> | **Area, Weapon**       |                     **[Maneuver](../../../rule/combat/turn.md)** |
> |------------------------|---------------------------------:|
> | **📏 3 cube within 1** | **🎯 Each creature in the area** |
>
> **Power Roll + 2:**
>
> - **≤11:** A < 0 [restrained](../../../condition/restrained.md) (save ends)
> - **12-16:** A < 1 [restrained](../../../condition/restrained.md) (save ends)
> - **17+:** A < 2 [restrained](../../../condition/restrained.md) (save ends)
>
> **Effect:** The area is [difficult terrain](../../../movement/difficult-terrain.md) for enemies.

> ❗️ **Skitter**
>
> | **-**       | **[Triggered action](../../../rule/combat/triggered-action.md)** |
> |-------------|---------------------:|
> | **📏 Self** |          **🎯 Self** |
>
> **Trigger:** The spider or any ally riding the spider takes damage.
>
> **Effect:** The damage is halved, and the spider [shifts](../../../movement/shifting.md) up to 2 squares after the triggering effect resolves.

> ⭐️ **Ride Launcher**
>
> Any ally who leaps off the back of the spider can jump up to 6 squares without making a test, and takes no damage if they fall during the jump. After any ally jumps, the first melee strike they make on the same turn gains an edge.

> ⭐️ **Wide Back**
>
> While riding the spider, two size 1 allies can occupy the same space.
