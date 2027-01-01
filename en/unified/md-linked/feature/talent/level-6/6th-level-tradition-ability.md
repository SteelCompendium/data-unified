---
class: talent
effects:
    - effect: Your [talent tradition](../level-1/talent-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 6th-Level Chronopathy Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Telekinesis Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Telepathy Abilities

        Choose one of the following abilities.
level: "6"
name: 6th-Level Tradition Ability
scc: mcdm.heroes.v1/feature.talent.level-6/6th-level-tradition-ability
type: feature
---

Your [talent tradition](../level-1/talent-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 6th-Level Chronopathy Abilities

Choose one of the following abilities.

### Fate {data-scc="mcdm.heroes.v1/feature.ability.talent.level-6/fate" data-cost="9 Clarity" data-subclass="chronopathy"}


*Your foe gets a glimpse of how it will end for them.*

| **Chronopathy, Psionic, [Melee](../../../rule/combat/melee.md)** |  **[Main action](../../../rule/combat/turn.md)** |
|---------------------------------|-----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 2**                  | **🎯 One enemy** |

**Effect:** The target has [damage weakness](../../../rule/damage/damage-weakness.md) 5 until the end of your next [turn](../../../rule/combat/turn.md). Whenever the target takes damage while they have this weakness, they are [knocked prone](../../../condition/prone.md).

**Strained:** This ability gains the [Strike](../../../rule/combat/strike.md) keyword as the vision hurts the target's psyche. You make a [power roll](../../../rule/dice/power-roll.md), then are [weakened](../../../condition/weakened.md) (save ends).

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 8 + P psychic damage
- **12-16:** 13 + P psychic damage
- **17+:** 17 + P psychic damage

### Stasis Field {data-scc="mcdm.heroes.v1/feature.ability.talent.level-6/stasis-field" data-cost="9 Clarity" data-subclass="chronopathy"}


*Keep everything as it was. Ignore everything that will be.*

| **Area, Chronopathy, Psionic, [Ranged](../../../rule/combat/ranged.md)** |                             **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------|--------------------------------------------:|
| **📏 4 [cube](../../../rule/combat/cube.md) within 10**                | **🎯 Each creature and object in the area** |

**Effect:** The area is frozen in time until the start of your next [turn](../../../rule/combat/turn.md). Each object in the area is [restrained](../../../condition/restrained.md) and can't fall until the effect ends. Until the effect ends, creatures in the area who are reduced to 0 [Stamina](../../../rule/health/stamina.md) or would die stay alive, and objects in the area that are reduced to 0 [Stamina](../../../rule/health/stamina.md) remain undestroyed.

Make a [power roll](../../../rule/dice/power-roll.md) that targets each enemy in the area.

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** P < WEAK, the target is [slowed](../../../condition/slowed.md) until the effect ends
- **12-16:** P < AVERAGE, the target's [speed](../../../rule/character/speed.md) is 0 until the effect ends
- **17+:** P < STRONG, the target is [restrained](../../../condition/restrained.md) until the effect ends

**Strained:** Any creature or object [force moved](../../../movement/forced-movement.md) in the area takes 2 corruption damage for each square of the area they enter. Creatures and objects [restrained](../../../condition/restrained.md) in the area can be [force moved](../../../movement/forced-movement.md). You are [restrained](../../../condition/restrained.md) until the effect ends.

## 6th-Level Telekinesis Abilities

Choose one of the following abilities.

### Gravitic Well {data-scc="mcdm.heroes.v1/feature.ability.talent.level-6/gravitic-well" data-cost="9 Clarity" data-subclass="telekinesis"}


*You bend gravity into a fine point and pull your foes toward it.*

| **Area, Psionic, [Ranged](../../../rule/combat/ranged.md), Telekinesis** |                             **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------|--------------------------------------------:|
| **📏 4 [cube](../../../rule/combat/cube.md) within 10**                | **🎯 Each enemy and object in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 6 damage; vertical [pull](../../../movement/forced-movement.md) 5 toward the center of the area
- **12-16:** 9 damage; vertical [pull](../../../movement/forced-movement.md) 7 toward the center of the area
- **17+:** 13 damage; vertical [pull](../../../movement/forced-movement.md) 10 toward the center of the area

**Effect:** Targets closest to the center of the area are [pulled](../../../movement/forced-movement.md) first.

**Strained:** The size of the area increases by 2. You also target yourself and each ally within [distance](../../../rule/combat/distance.md).

### Greater Kinetic Grip {data-scc="mcdm.heroes.v1/feature.ability.talent.level-6/greater-kinetic-grip" data-cost="9 Clarity" data-subclass="telekinesis"}


*You raise the target into the air without breaking a sweat.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)**, **Strike, Telekinesis** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                             | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** [Slide](../../../movement/forced-movement.md) 4 + R; M < WEAK, the [forced movement](../../../movement/forced-movement.md) is vertical
- **12-16:** [Slide](../../../movement/forced-movement.md) 8 + R; M < AVERAGE, the [forced movement](../../../movement/forced-movement.md) is vertical
- **17+:** [Slide](../../../movement/forced-movement.md) 12 + R; [prone](../../../condition/prone.md); M < STRONG, the [forced movement](../../../movement/forced-movement.md) is vertical

**Strained:** The [forced movement](../../../movement/forced-movement.md) ignores [stability](../../../rule/character/stability.md). You take 2d6 damage and are [weakened](../../../condition/weakened.md) (save ends).

## 6th-Level Telepathy Abilities

Choose one of the following abilities.

### Synaptic Conditioning {data-scc="mcdm.heroes.v1/feature.ability.talent.level-6/synaptic-conditioning" data-cost="9 Clarity" data-subclass="telepathy"}


*It's a subtle mindset shift. It's not that they're your enemy—you just don't like them!*

| **Psionic, [Melee](../../../rule/combat/melee.md)**, **Strike, Telepathy** |     **[Main action](../../../rule/combat/turn.md)** |
|-------------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 2**                            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 10 psychic damage; the target takes a [bane](../../../rule/dice/bane.md) on [ability rolls](../../../rule/dice/ability-roll.md) made to harm you or your allies (save ends)
- **12-16:** 14 psychic damage; the target has a double [bane](../../../rule/dice/bane.md) on [ability rolls](../../../rule/dice/ability-roll.md) made to harm you or your allies (save ends)
- **17+:** 20 psychic damage; the target considers you and your allies to be their allies when using abilities and features (save ends)

**Strained:** While the target is under this effect, you no longer consider your enemies to be your enemies when using your abilities and features.

### Synaptic Dissipation {data-scc="mcdm.heroes.v1/feature.ability.talent.level-6/synaptic-dissipation" data-cost="9 Clarity" data-subclass="telepathy"}


*You manipulate your enemies' minds and make them wonder if you were ever really there in the first place.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Telepathy** |   **[Maneuver](../../../rule/combat/turn.md)** |
|----------------------------------------|---------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                       | **🎯 Special** |

**Effect:** You target a number of creatures with this ability determined by the outcome of your [power roll](../../../rule/dice/power-roll.md). You and your allies are invisible to each target until the start of your next [turn](../../../rule/combat/turn.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** Two creatures
- **12-16:** Three creatures
- **17+:** Five creatures

**Strained:** The effect ends early if you take damage from an enemy's ability.
