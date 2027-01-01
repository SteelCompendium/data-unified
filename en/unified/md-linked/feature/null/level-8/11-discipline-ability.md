---
class: "null"
effects:
    - effect: Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 11 discipline to use.
level: "8"
name: 11-Discipline Ability
scc: mcdm.heroes.v1/feature.null.level-8/11-discipline-ability
type: feature
---

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 11 discipline to use.

## Arcane Purge {data-scc="mcdm.heroes.v1/feature.ability.null.level-8/arcane-purge" data-cost="11 Discipline"}


*You focus your [null field](../level-1/null-field.md) into a pressure point strike that prevents your foe from channeling sorcery.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 13 + A damage; M < WEAK, the target is suppressed (save ends)
- **12-16:** 19 + A damage; M < AVERAGE, the target is suppressed (save ends)
- **17+:** 24 + A damage; M < STRONG, the target is suppressed (save ends)

**Effect:** While suppressed, a target takes psychic damage equal to twice your [Intuition](../../../rule/character/intuition.md) score at the start of their [turns](../../../rule/combat/turn.md), whenever they use a [supernatural](../../../rule/general/supernatural.md) ability, or whenever they use an ability that costs Malice.

## Phase Hurl {data-scc="mcdm.heroes.v1/feature.ability.null.level-8/phase-hurl" data-cost="11 Discipline"}


*You throw your foe out of phase with this manifold, causing them to harm other enemies as they return.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 9 + A damage; [push](../../../movement/forced-movement.md) 5; I < WEAK, [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** 13 + A damage; [push](../../../movement/forced-movement.md) 7; I < AVERAGE, [dazed](../../../condition/dazed.md) (save ends)
- **17+:** 18 + A damage; [push](../../../movement/forced-movement.md) 10; I < STRONG, [dazed](../../../condition/dazed.md) (save ends)

**Effect:** The target and each creature or object they collide with from this [forced movement](../../../movement/forced-movement.md) takes psychic damage equal to the total number of squares the target was force moved. While the target is [dazed](../../../condition/dazed.md) this way, they see glimpses of creatures from other parts of the timescape.

## Scalar Assault {data-scc="mcdm.heroes.v1/feature.ability.null.level-8/scalar-assault" data-cost="11 Discipline"}


*You warp reality to grow a limb for just a moment and make a single devastating attack.*

| **Area, Psionic**      |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------|------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 1** | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 12 psychic damage; [push](../../../movement/forced-movement.md) 3
- **12-16:** 17 psychic damage; [push](../../../movement/forced-movement.md) 5
- **17+:** 23 psychic damage; [push](../../../movement/forced-movement.md) 7

## Synaptic Anchor {data-scc="mcdm.heroes.v1/feature.ability.null.level-8/synaptic-anchor" data-cost="11 Discipline" data-subtype="triggered"}


*You disrupt an enemy's strike and create a feedback loop in their mind, preventing them from focusing on future attacks.*

| **Psionic**            |           **Free [triggered](../../../rule/combat/triggered-action.md)** |
|------------------------|-----------------------------:|
| **📏 Self; see below** |  **🎯 Self or one creature** |

**Trigger:** The target takes damage from another creature's ability while in the area of your [Null Field](../level-1/null-field.md) ability.

**Effect:** The target takes half the damage, and if the triggering creature has I < AVERAGE, they are [dazed](../../../condition/dazed.md) (save ends). While the triggering creature is [dazed](../../../condition/dazed.md) this way, they take psychic damage equal to your [Intuition](../../../rule/character/intuition.md) score whenever they use a main action.
