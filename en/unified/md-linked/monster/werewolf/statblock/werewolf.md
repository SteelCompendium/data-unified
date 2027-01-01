---
agility: 2
ev: "36"
free_strike: 5
intuition: 1
keywords:
    - Accursed
    - Humanoid
    - Werebeast
level: 1
might: 3
name: Werewolf
organization: Solo
presence: 1
reason: -1
scc: mcdm.monsters.v1/monster.werewolf.statblock/werewolf
size: 1M
speed: 7
stability: 0
stamina: "200"
type: statblock
---

| Accursed, Humanoid, Werebeast |         -          |      Level 1       |         Solo          |        EV 36         |
|:-----------------------------:|:------------------:|:------------------:|:---------------------:|:--------------------:|
|        **1M**<br>Size         |   **7**<br>Speed   | **200**<br>Stamina |  **0**<br>Stability   | **5**<br>Free Strike |
|       **-**<br>Immunity       | **- **<br>Movement |         -          | **-**<br>With Captain |  **-**<br>Weakness   |
|        **+3**<br>Might        | **+2**<br>Agility  |  **-1**<br>Reason  |  **+1**<br>Intuition  |  **+1**<br>Presence  |

> ☠️ **Solo Monster**
>
> **[End Effect](../../../rule/monster/end-effect.md):** At the end of each of their turns, the werewolf can take 5 damage to end one effect on them that can be ended by a [saving throw](../../../rule/general/saving-throw.md). This damage can't be reduced in any way.
>
> **Solo Turns:** The werewolf can take two turns each round. They can't take turns consecutively.

> ⭐️ **Accursed Rage**
>
> The werewolf's ferocity is expressed through rage, and their abilities can inflict rage points on any enemy except a stormwight [fury](../../../class/fury.md). A creature who starts their turn with 10 or more rage expends their rage. Then before taking their turn, they must [shift](../../../movement/shifting.md) up to their speed toward the nearest creature and make a melee [free strike](../../../feature/common/main-actions/free-strike.md) against them. A creature who takes damage from this [free strike](../../../feature/common/main-actions/free-strike.md) gains 1 rage. Accumulated rage disappears after a character finishes a respite.

> ⭐️ **Shapeshifter**
>
> The werewolf enters combat in their hybrid humanoid form. Their shape can't be changed by any external effect.

> ⭐️ **Vukenstep**
>
> The werewolf ignores [difficult terrain](../../../movement/difficult-terrain.md).

> 🗡 **Accursed Bite ([Signature Ability](../../../rule/combat/signature-ability.md))**
>
> | **Charge, Melee, Strike, Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
> |-----------------------------------|------------------------------:|
> | **📏 Melee 1**                    | **🎯 One creature or object** |
>
> **Power Roll + 3:**
>
> - **≤11:** 9 damage; the target gains 2 rage
> - **12-16:** 13 damage; the target gains 4 rage
> - **17+:** 16 damage; the target gains 5 rage
>
> **2 Malice:** If the target has P < 0, they are afflicted with lycanthropy. Each time the target is unaffected by the [potency](../../../rule/character/potency.md) effect, the [potency](../../../rule/character/potency.md) increases by 1 the next time the werewolf uses the ability against the same target. A creature afflicted with lycanthropy gains 2 rage at the end of each of their turns whenever they're in combat. Their rage doesn't disappear after finishing a respite and they must complete the [Find a Cure](../../../project/find-a-cure.md) downtime project in "Draw Steel: Heroes" to end this effect.

> 🗡 **Ripping Claws**
>
> | **Melee, Strike, Weapon** |                 **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|--------------------------------:|
> | **📏 Melee 1**            | **🎯 Two creatures or objects** |
>
> **Power Roll + 3:**
>
> - **≤11:** 8 damage; M < 1 [bleeding](../../../condition/bleeding.md) (save ends)
> - **12-16:** 11 damage; the target gains 1 rage; M < 2 [bleeding](../../../condition/bleeding.md) (save ends)
> - **17+:** 14 damage; the target gains 3 rage; M < 3 [bleeding](../../../condition/bleeding.md) (save ends)

> ❇️ **Berserker Slash (3 Malice)**
>
> | **Area, Weapon** |                          **[Main action](../../../rule/combat/turn.md)** |
> |------------------|-----------------------------------------:|
> | **📏 1 burst**   | **🎯 Each enemy and object in the area** |
>
> **Power Roll + 3:**
>
> - **≤11:** 4 damage; [push](../../../movement/forced-movement.md) 2
> - **12-16:** 6 damage; [push](../../../movement/forced-movement.md) 3; the target gains 1 rage
> - **17+:** 7 damage; [slide](../../../movement/forced-movement.md) 3; the target gains 3 rage
>
> **Effect:** The werewolf [shifts](../../../movement/shifting.md) up to their speed before using this ability.

> 👤 **Wall Leap**
>
> | **-**       | **[Maneuver](../../../rule/combat/turn.md)** |
> |-------------|-------------:|
> | **📏 Self** |  **🎯 Self** |
>
> **Effect:** The werewolf jumps up to 4 squares. If they end this jump at a wall, the werewolf jumps off the wall up to 4 squares and can make a melee [free strike](../../../feature/common/main-actions/free-strike.md). If the target of the [free strike](../../../feature/common/main-actions/free-strike.md) has M < 2, they are knocked [prone](../../../condition/prone.md).

> ❗️ **Facepalm and Head Slam (2 Malice)**
>
> | **Melee**      |           **[Triggered action](../../../rule/combat/triggered-action.md)** |
> |----------------|-------------------------------:|
> | **📏 Melee 1** | **🎯 The triggering creature** |
>
> **Trigger:** A creature within distance targets the werewolf with a melee ability after charging or moving 2 or more squares in a straight line toward them.
>
> **Effect:** The target is knocked [prone](../../../condition/prone.md) and takes 5 damage before the [triggered action](../../../rule/combat/triggered-action.md) is resolved.

> ☠️ **Howl ([Villain Action](../../../rule/monster/villain-action.md) 1)**
>
> | **Area**       |                         **-** |
> |----------------|------------------------------:|
> | **📏 5 burst** | **🎯 Each enemy in the area** |
>
> **Effect:** Each target makes an Intuition test.
>
> - **≤11:** The target must move their speed in a straight line away from the werewolf; [frightened](../../../condition/frightened.md) (save ends)
> - **12-16:** [Frightened](../../../condition/frightened.md) (EoT)
> - **17+:** No effect
>
> **Effect:** Any enemy in the encounter who has 1 or more rage gains 4 rage and howls along with the werewolf.

> ☠️ **Full Wolf ([Villain Action](../../../rule/monster/villain-action.md) 2)**
>
> | **-**       |       **-** |
> |-------------|------------:|
> | **📏 Self** | **🎯 Self** |
>
> **Effect:** The werewolf transforms into a massive wolf of size 3 until they die or until the end of the encounter. They move to a space that can accommodate their new size and [push](../../../movement/forced-movement.md) [adjacent](../../../rule/combat/adjacent.md) creatures out of their way. While in wolf form, they have speed 10 and stability 2, their strikes gain a +2 damage bonus and bestow an additional 1 rage, and the [potency](../../../rule/character/potency.md) of Accursed Bite increases by 1.

> ☠️ **Rampage ([Villain Action](../../../rule/monster/villain-action.md) 3)**
>
> | **Area, Weapon** |                             **-** |
> |------------------|----------------------------------:|
> | **📏 2 burst**   |  **🎯 Each creature in the area** |
>
> **Power Roll + 3:**
>
> - **≤11:** 5 damage; the target gains 2 rage; M < 1 [bleeding](../../../condition/bleeding.md) (save ends)
> - **12-16:** 8 damage; the target gains 4 rage; M < 2 [bleeding](../../../condition/bleeding.md) (save ends)
> - **17+:** 11 damage; the target gains 8 rage; M < 3 [bleeding](../../../condition/bleeding.md) (save ends)
>
> **Effect:** The werewolf [shifts](../../../movement/shifting.md) up to their speed before and after using this ability.
