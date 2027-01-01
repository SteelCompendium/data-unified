---
class: shadow
effects:
    - effect: Your [shadow college](../level-1/shadow-college.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 2nd-Level Black Ash Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Caustic Alchemy Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Harlequin Mask Ability

        Choose one of the following abilities.
level: "2"
name: 2nd-Level College Ability
scc: mcdm.heroes.v1/feature.shadow.level-2/2nd-level-college-ability
type: feature
---

Your [shadow college](../level-1/shadow-college.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 2nd-Level Black Ash Ability

Choose one of the following abilities.

### In a Puff of Ash {data-scc="mcdm.heroes.v1/feature.ability.shadow.level-2/in-a-puff-of-ash" data-cost="5 Insight" data-subclass="black-ash"}


*You enchant a [strike](../../../rule/combat/strike.md) with your [teleportation](../../../movement/teleport.md) magic.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**               | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 6 + A damage; you can [teleport](../../../movement/teleport.md) the target 1 square
- **12-16:** 10 + A damage; you can [teleport](../../../movement/teleport.md) the target up to 3 squares
- **17+:** 14 + A damage; you can [teleport](../../../movement/teleport.md) the target up to 5 squares

### Too Slow {data-scc="mcdm.heroes.v1/feature.ability.shadow.level-2/too-slow" data-cost="5 Insight" data-subclass="black-ash" data-subtype="triggered"}


*Your foe made a big mistake.*

| **-**                  | **Free [triggered](../../../rule/combat/triggered-action.md)** |
|------------------------|-------------------:|
| **📏 Self; see below** |        **🎯 Self** |

**Trigger:** You use your [In All This Confusion](../../ability/shadow/level-1/in-all-this-confusion.md) ability.

**Effect:** You ignore any effects associated with the damage that triggered your [In All This Confusion](../../ability/shadow/level-1/in-all-this-confusion.md) ability. Before you [teleport](../../../movement/teleport.md), you can make a [free strike](../../common/main-actions/free-strike.md) against a creature who damaged you to trigger [In All This Confusion](../../ability/shadow/level-1/in-all-this-confusion.md). After you [teleport](../../../movement/teleport.md), you can spend a [Recovery](../../../rule/health/recoveries.md).

## 2nd-Level Caustic Alchemy Ability

Choose one of the following abilities.

### Sticky Bomb {data-scc="mcdm.heroes.v1/feature.ability.shadow.level-2/sticky-bomb" data-cost="5 Insight" data-subclass="caustic-alchemy"}


*Explosives are best when they're attached to an enemy.*

| **[Ranged](../../../rule/combat/ranged.md)**       |     **[Main action](../../../rule/combat/turn.md)** |
|------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10** | **🎯 One creature** |

**Effect:** You attach a small bomb to a creature. If you are hidden from the creature, they don't notice the bomb and you remain hidden. The creature otherwise notices the bomb and can disarm and remove it as a main action. If they don't, at the end of your next [turn](../../../rule/combat/turn.md), the bomb detonates. When the bomb detonates, you make a [power roll](../../../rule/dice/power-roll.md) targeting each enemy within 2 squares of it.

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 4 + A fire damage
- **12-16:** 7 + A fire damage
- **17+:** 11 + A fire damage

### Stink Bomb {data-scc="mcdm.heroes.v1/feature.ability.shadow.level-2/stink-bomb" data-cost="5 Insight" data-subclass="caustic-alchemy"}


*Putrid yellow gas explodes from a bomb you toss.*

| **Area, [Ranged](../../../rule/combat/ranged.md)**        |                  **[Main action](../../../rule/combat/turn.md)** |
|-------------------------|---------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 10** | **🎯 Each creature in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 2 poison damage
- **12-16:** 5 poison damage
- **17+:** 7 poison damage

**Effect:** The gas remains in the area until the end of the encounter. Any creature who starts their [turn](../../../rule/combat/turn.md) in the area and has M < AVERAGE is [weakened](../../../condition/weakened.md) (save ends).

## 2nd-Level Harlequin Mask Ability

Choose one of the following abilities.

### Machinations of Sound {data-scc="mcdm.heroes.v1/feature.ability.shadow.level-2/machinations-of-sound" data-cost="5 Insight" data-subclass="harlequin-mask"}


*Illusory sounds make your foes reposition themselves as they cower or investigate the disturbance.*

| **Area, Magic, [Ranged](../../../rule/combat/ranged.md)** |                     **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------------|---------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 10** | **🎯 Each creature in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** [Slide](../../../movement/forced-movement.md) 4
- **12-16:** [Slide](../../../movement/forced-movement.md) 5
- **17+:** [Slide](../../../movement/forced-movement.md) 7

**Effect:** This [forced movement](../../../movement/forced-movement.md) ignores [stability](../../../rule/character/stability.md). Instead, the [forced movement](../../../movement/forced-movement.md) is reduced by a number equal to the target's [Intuition](../../../rule/character/intuition.md) score.

### So Gullible {data-scc="mcdm.heroes.v1/feature.ability.shadow.level-2/so-gullible" data-cost="5 Insight" data-subclass="harlequin-mask" data-subtype="triggered"}


*When your enemy strikes, you reveal you were in a different place all along.*

| **Magic**            | **Free [triggered](../../../rule/combat/triggered-action.md)** |
|----------------------|-------------------:|
| **📏 Self**          |        **🎯 Self** |

**Trigger:** Another creature targets you with a [strike](../../../rule/combat/strike.md).

**Effect:** You use your [Clever Trick](../../ability/shadow/level-1/clever-trick.md) ability with no insight cost against the triggering creature and strike. You can [teleport](../../../movement/teleport.md) to an unoccupied space within 3 squares of that creature and can make a [free strike](../../common/main-actions/free-strike.md) against them. You can then spend a [Recovery](../../../rule/health/recoveries.md).
