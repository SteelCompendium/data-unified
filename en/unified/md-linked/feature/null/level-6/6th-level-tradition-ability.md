---
class: "null"
effects:
    - effect: Your [null tradition](../level-1/null-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 6th-Level Chronokinetic Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Cryokinetic Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Metakinetic Abilities

        Choose one of the following abilities.
level: "6"
name: 6th-Level Tradition Ability
scc: mcdm.heroes.v1/feature.null.level-6/6th-level-tradition-ability
type: feature
---

Your [null tradition](../level-1/null-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 6th-Level Chronokinetic Abilities

Choose one of the following abilities.

### Interphase {data-scc="mcdm.heroes.v1/feature.ability.null.level-6/interphase" data-cost="9 Discipline" data-subclass="chronokinetic"}


*You slip into a faster timestream to act more quickly.*

| **Psionic** | **[Main action](../../../rule/combat/turn.md)** |
|-------------|----------------:|
| **📏 Self** |     **🎯 Self** |

**Effect:** You can use up to three [signature abilities](../../../rule/combat/signature-ability.md), each of which gains an [edge](../../../rule/dice/edge.md).

### Phase Step {data-scc="mcdm.heroes.v1/feature.ability.null.level-6/phase-step" data-cost="9 Discipline" data-subclass="chronokinetic"}


*You weaken your connection to this manifold, allowing you to move through and damage enemies.*

| **[Melee](../../../rule/combat/melee.md), Psionic, Weapon** | **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|----------------:|
| **📏 Self; see below**     |     **🎯 Self** |

**Effect:** You can [shift](../../../movement/shifting.md) up to your [speed](../../../rule/character/speed.md), and squares occupied by enemies or objects are not [difficult terrain](../../../movement/difficult-terrain.md) for this [shift](../../../movement/shifting.md). You make one [power roll](../../../rule/dice/power-roll.md) that targets each enemy you moved through during this [shift](../../../movement/shifting.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 6 damage; M < WEAK, [dazed](../../../condition/dazed.md)
- **12-16:** 8 damage; M < AVERAGE, [dazed](../../../condition/dazed.md)
- **17+:** 12 damage; M < STRONG, [dazed](../../../condition/dazed.md)

## 6th-Level Cryokinetic Abilities

Choose one of the following abilities.

### Ice Pillars {data-scc="mcdm.heroes.v1/feature.ability.null.level-6/ice-pillars" data-cost="9 Discipline" data-subclass="cryokinetic"}


*Pillars of ice erupt from the ground and launch your foes into the air.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |                   **[Main action](../../../rule/combat/turn.md)** |
|---------------------|----------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 Three creatures or objects** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** Vertical [slide](../../../movement/forced-movement.md) 6
- **12-16:** Vertical [slide](../../../movement/forced-movement.md) 8
- **17+:** Vertical [slide](../../../movement/forced-movement.md) 10

**Effect:** The pillars vanish as soon as the effects of the [forced movement](../../../movement/forced-movement.md) are resolved.

### Wall of Ice {data-scc="mcdm.heroes.v1/feature.ability.null.level-6/wall-of-ice" data-cost="9 Discipline" data-subclass="cryokinetic"}


*You create a wall of ice.*

| **Area, Psionic, [Ranged](../../../rule/combat/ranged.md)** | **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|----------------:|
| **📏 10 wall within 10**  |  **🎯 Special** |

**Effect:** You can place this wall in occupied squares, [sliding](../../../movement/forced-movement.md) each creature in the area into the nearest unoccupied space of your choice. The wall remains until the end of the encounter or until you are [dying](../../../rule/health/dying.md). The wall's squares are treated as stone squares for the purpose of damage, and you and allies can move freely through the wall. Each enemy who enters a square [adjacent](../../../rule/combat/adjacent.md) to the wall and has M < AVERAGE is [slowed](../../../condition/slowed.md) (save ends). Each enemy who is [force moved](../../../movement/forced-movement.md) into the wall and has M < AVERAGE is [restrained](../../../condition/restrained.md) (save ends).

## 6th-Level Metakinetic Abilities

Choose one of the following abilities.

### Gravitic Charge {data-scc="mcdm.heroes.v1/feature.ability.null.level-6/gravitic-charge" data-cost="9 Discipline" data-subclass="metakinetic"}


*You channel your discipline into momentum that defies gravity.*

| **Psionic** | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------|-------------:|
| **📏 Self** |  **🎯 Self** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** Vertical [slide](../../../movement/forced-movement.md) 5
- **12-16:** Vertical [slide](../../../movement/forced-movement.md) 7
- **17+:** Vertical [slide](../../../movement/forced-movement.md) 9

**Effect:** This movement ignores [stability](../../../rule/character/stability.md). If you [slide](../../../movement/forced-movement.md) into another creature, you resolve damage to both of you as if your [force movement](../../../movement/forced-movement.md) had ended, but you keep moving through that creature's space.

### Iron Body {data-scc="mcdm.heroes.v1/feature.ability.null.level-6/iron-body" data-cost="9 Discipline" data-subclass="metakinetic"}


*You focus until your body becomes as hard as iron.*

| **Psionic** | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------|-------------:|
| **📏 Self** |  **🎯 Self** |

**Effect:** You gain 20 [temporary Stamina](../../../rule/health/temporary-stamina.md). Additionally, until the end of the encounter, your [stability](../../../rule/character/stability.md) gains a [bonus](../../../rule/dice/bonuses-and-penalties.md) equal to your [Intuition](../../../rule/character/intuition.md) score.
