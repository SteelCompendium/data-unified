---
class: "null"
effects:
    - effect: Your [null tradition](../level-1/null-tradition.md) grants your choice of one of two abilities.
    - effect: |-
        ##### 2nd-Level Chronokinetic Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Cryokinetic Ability

        Choose one of the following [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 2nd-Level Metakinetic Ability

        Choose one of the following abilities.
level: "2"
name: 2nd-Level Tradition Ability
scc: mcdm.heroes.v1/feature.null.level-2/2nd-level-tradition-ability
type: feature
---

Your [null tradition](../level-1/null-tradition.md) grants your choice of one of two abilities.

## 2nd-Level Chronokinetic Ability

Choose one of the following abilities.

### Blur {data-scc="mcdm.heroes.v1/feature.ability.null.level-2/blur" data-cost="5 Discipline" data-subclass="chronokinetic"}


*You release stored time, allowing you to act twice.*

| **Psionic** | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------|-------------:|
| **📏 Self** |  **🎯 Self** |

**Effect:** You can use a signature or [heroic ability](../../../rule/general/heroic-ability.md). You gain an [edge](../../../rule/dice/edge.md) on that ability's [power rolls](../../../rule/dice/power-roll.md).

### Force Redirected {data-scc="mcdm.heroes.v1/feature.ability.null.level-2/force-redirected" data-cost="5 Discipline" data-subclass="chronokinetic"}


*The force of your [strike](../../../rule/combat/strike.md) moves your target in a surprising direction.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 3**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 8 + A damage; [slide](../../../movement/forced-movement.md) 1
- **12-16:** 12 + A damage; [slide](../../../movement/forced-movement.md) 3
- **17+:** 16 + A damage; [slide](../../../movement/forced-movement.md) 5

## 2nd-Level Cryokinetic Ability

Choose one of the following [heroic abilities](../../../rule/general/heroic-ability.md).

### Entropic Field {data-scc="mcdm.heroes.v1/feature.ability.null.level-2/entropic-field" data-cost="5 Discipline" data-subclass="cryokinetic"}


*You drastically increase the local entropy.*

| **Area, Psionic, Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 1**    | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 6 cold damage; A < WEAK, [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 9 cold damage; A < AVERAGE, [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 13 cold damage; A < STRONG, [slowed](../../../condition/slowed.md) (save ends)

### Heat Sink {data-scc="mcdm.heroes.v1/feature.ability.null.level-2/heat-sink" data-cost="5 Discipline" data-subclass="cryokinetic"}


*You absorb ambient heat, coating the ground in frost and precipitating snow from the air.*

| **Psionic** | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------|-------------:|
| **📏 Self** |  **🎯 Self** |

**Effect:** Until the start of your next [turn](../../../rule/combat/turn.md), the size of your [Null Field](../level-1/null-field.md) ability increases by 1, and you and any ally benefit from [concealment](../../../rule/combat/concealment.md) while in the area. At the end of this [turn](../../../rule/combat/turn.md), each enemy in the area takes cold damage equal to your [Intuition](../../../rule/character/intuition.md) score.

## 2nd-Level Metakinetic Ability

Choose one of the following abilities.

### Gravitic Strike {data-scc="mcdm.heroes.v1/feature.ability.null.level-2/gravitic-strike" data-cost="5 Discipline" data-subclass="metakinetic"}


*Your fist emanates gravitic force that pulls a distant enemy closer.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 3**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 8 + A psychic damage; vertical [pull](../../../movement/forced-movement.md) 3
- **12-16:** 12 + A psychic damage; vertical [pull](../../../movement/forced-movement.md) 5
- **17+:** 16 + A psychic damage; vertical [pull](../../../movement/forced-movement.md) 7

### Kinetic Shield {data-scc="mcdm.heroes.v1/feature.ability.null.level-2/kinetic-shield" data-cost="5 Discipline" data-subclass="metakinetic"}


*You manifest a force barrier that absorbs incoming kinetic energy.*

| **Psionic** | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------|-------------:|
| **📏 Self** |  **🎯 Self** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** You gain 10 [temporary Stamina](../../../rule/health/temporary-stamina.md).
- **12-16:** You gain 15 [temporary Stamina](../../../rule/health/temporary-stamina.md).
- **17+:** You gain 20 [temporary Stamina](../../../rule/health/temporary-stamina.md).

**Effect:** While you have [temporary Stamina](../../../rule/health/temporary-stamina.md) from this ability, you can't be made [bleeding](../../../condition/bleeding.md) even while [dying](../../../rule/health/dying.md).
