---
agility: 2
ev: "28"
free_strike: 6
immunities:
    - Fire 5
intuition: 2
keywords:
    - Goblin
    - Hobgoblin
    - Humanoid
    - Infernal
level: 5
might: 0
movement: Hover, teleport
name: Hobgoblin War Mage
organization: Elite
presence: 2
reason: 3
role: Controller
scc: mcdm.monsters.v1/monster.hobgoblin.statblock/hobgoblin-war-mage
size: 1M
speed: 5
stability: 0
stamina: "120"
type: statblock
---

| Goblin, Hobgoblin, Humanoid, Infernal |                -                |      Level 5       |   Elite Controller    |        EV 28         |
|:-------------------------------------:|:-------------------------------:|:------------------:|:---------------------:|:--------------------:|
|            **1M**<br>Size             |         **5**<br>Speed          | **120**<br>Stamina |  **0**<br>Stability   | **6**<br>Free Strike |
|        **Fire 5**<br>Immunity         | **Hover, teleport**<br>Movement |         -          | **-**<br>With Captain |  **-**<br>Weakness   |
|            **0**<br>Might             |        **+2**<br>Agility        |  **+3**<br>Reason  |  **+2**<br>Intuition  |  **+2**<br>Presence  |

> 🔳 **Hellfire (Signature Ability)**
>
> | **Area, Magic, Ranged** |               **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
> |-------------------------|------------------------------:|
> | **📏 3 cube within 10** | **🎯 Each enemy in the area** |
>
> **Power Roll + 3:**
>
> - **≤11:** 5 fire damage; M < 1 [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
> - **12-16:** 9 fire damage; M < 2 [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
> - **17+:** 11 fire damage; M < 3 [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
>
> **Effect:** Before using this ability, the war mage can [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) a creature within 10 squares of them up to 2 squares.

> 🏹 **Enchantments of War**
>
> | **Magic, Ranged** |   **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
> |-------------------|------------------:|
> | **📏 Ranged 10**  | **🎯 Two allies** |
>
> **Effect:** Each target gains 10 temporary [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) and has a double edge on their next power roll. The war mage can spend any amount of their current [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) to increase the temporary [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) each target gains by an equivalent amount.

> 🔳 **Unhallowed Ground (3 [Malice](scc.v1:mcdm.monsters.v1/rule.monster/malice))**
>
> | **Area, Magic, Ranged** |   **[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
> |-------------------------|---------------:|
> | **📏 5 cube within 10** | **🎯 Special** |
>
> **Effect:** The war mage consecrates the area and causes it to smolder until the end of the encounter. The area is [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain) and any enemy in the area has fire weakness 10.

> ❗️ **Magic Siphon**
>
> | **Magic, Ranged** |           **[Triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)** |
> |-------------------|-------------------------------:|
> | **📏 Ranged 10**  | **🎯 The triggering creature** |
>
> **Trigger:** A creature within distance uses a magic ability.
>
> **Effect:** Any damage dealt or [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) regained from the creature's ability is halved. The war mage regains [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) equal to the remaining damage dealt or [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) regained.

> ⭐️ **Infernal Ichor**
>
> When the war mage is reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), they spray burning blood. Each creature [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the war mage takes 3 fire damage.

> ⭐️ **Despair, You Who Face Death**
>
> Any enemy within 2 squares of the war mage has a −2 penalty to saving throws.
