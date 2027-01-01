---
class: fury
effects:
    - effect: Your [primordial aspect](../level-1/primordial-aspect.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 2nd-Level Berserker Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Reaver Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Stormwight Ability

        Choose one of the following abilities.
level: "2"
name: 2nd-Level Aspect Ability
scc: mcdm.heroes.v1/feature.fury.level-2/2nd-level-aspect-ability
type: feature
---

Your [primordial aspect](../level-1/primordial-aspect.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 2nd-Level Berserker Ability

Choose one of the following abilities.

### Special Delivery {data-scc="mcdm.heroes.v1/feature.ability.fury.level-2/special-delivery" data-cost="5 Ferocity"}


*You ready?*

| **[Melee](../../../rule/combat/melee.md), Weapon** |            **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------|------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**    | **🎯 One willing ally** |

**Effect:** You vertically [push](../../../movement/forced-movement.md) the target up to 4 squares. This [forced movement](../../../movement/forced-movement.md) ignores the target's [stability](../../../rule/character/stability.md), and the target takes no damage from colliding with creatures or objects. At the end of this movement, the target can make a [free strike](../../common/main-actions/free-strike.md) that deals extra damage equal to your [Might](../../../rule/character/might.md) score.

### Wrecking Ball {data-scc="mcdm.heroes.v1/feature.ability.fury.level-2/wrecking-ball" data-cost="5 Ferocity"}


*It's easier to destroy than to create. Much easier, in fact!*

| **[Melee](../../../rule/combat/melee.md), Weapon**      | **[Maneuver](../../../rule/combat/turn.md)** |
|------------------------|-------------:|
| **📏 Self; see below** |  **🎯 Self** |

**Effect:** You move up to your [speed](../../../rule/character/speed.md) in a straight line. During this movement, you can move through mundane structures, including walls, which are [difficult terrain](../../../movement/difficult-terrain.md) for you. You automatically destroy each square of structure you move through and leave behind a square of [difficult terrain](../../../movement/difficult-terrain.md).

Additionally, you make one [power roll](../../../rule/dice/power-roll.md) that targets each enemy you move [adjacent](../../../rule/combat/adjacent.md) to during this movement.

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** [Push](../../../movement/forced-movement.md) 1
- **12-16:** [Push](../../../movement/forced-movement.md) 2
- **17+:** [Push](../../../movement/forced-movement.md) 3

## 2nd-Level Reaver Ability

Choose one of the following abilities.

### Death... Death! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-2/death-death" data-cost="5 Ferocity"}


*Your unbridled rage strikes terror in their hearts.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage; P < WEAK, [dazed](../../../condition/dazed.md) and [frightened](../../../condition/frightened.md) (save ends)
- **12-16:** 5 + M damage; P < AVERAGE, [dazed](../../../condition/dazed.md) and [frightened](../../../condition/frightened.md) (save ends)
- **17+:** 8 + M damage; P < STRONG, [dazed](../../../condition/dazed.md) and [frightened](../../../condition/frightened.md) (save ends)

### Phalanx-Breaker {data-scc="mcdm.heroes.v1/feature.ability.fury.level-2/phalanx-breaker" data-cost="5 Ferocity"}


*Organizing your forces like feckless creatures of Law. Pitiful.*

| **[Melee](../../../rule/combat/melee.md), Weapon**      | **[Main action](../../../rule/combat/turn.md)** |
|------------------------|----------------:|
| **📏 Self; see below** |     **🎯 Self** |

**Effect:** You [shift](../../../movement/shifting.md) up to your [speed](../../../rule/character/speed.md) and make one [power roll](../../../rule/dice/power-roll.md) that targets up to three enemies you move [adjacent](../../../rule/combat/adjacent.md) to during this [shift](../../../movement/shifting.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 2 damage; A < WEAK, [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** 4 damage; A < AVERAGE, [dazed](../../../condition/dazed.md) (save ends)
- **17+:** 6 damage; A < STRONG, [dazed](../../../condition/dazed.md) (save ends)

## 2nd-Level Stormwight Ability

Choose one of the following abilities.

### Apex Predator {data-scc="mcdm.heroes.v1/feature.ability.fury.level-2/apex-predator" data-cost="5 Ferocity"}


*I will hunt you down.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 4 damage; I < WEAK, [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 6 damage; I < AVERAGE, [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 10 damage; I < STRONG, [slowed](../../../condition/slowed.md) (save ends)

**Effect:** The target can't be hidden from you for 24 hours. Until the end of the encounter, whenever the target willingly moves, you can use a free [triggered action](../../../rule/combat/triggered-action.md) to move.

### Visceral Roar {data-scc="mcdm.heroes.v1/feature.ability.fury.level-2/visceral-roar" data-cost="5 Ferocity"}


*The sound of the storm within you staggers your opponents.*

| **Area, Magic** |               **[Main action](../../../rule/combat/turn.md)** |
|-----------------|------------------------------:|
| **📏 2 [burst](../../../rule/combat/burst.md)**  | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 2 damage; [push](../../../movement/forced-movement.md) 1; M < WEAK, [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** 5 damage; [push](../../../movement/forced-movement.md) 2; M < AVERAGE, [dazed](../../../condition/dazed.md) (save ends)
- **17+:** 7 damage; [push](../../../movement/forced-movement.md) 3; M < STRONG, [dazed](../../../condition/dazed.md) (save ends)

**Effect:** This ability deals your primordial [damage type](../../../rule/damage/damage-type.md) (see [Stormwight Kits](../stormwight-kits/kit-features.md)).
