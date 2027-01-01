---
class: fury
effects:
    - effect: Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 9 ferocity to use.
level: "5"
name: 9-Ferocity Ability
scc: mcdm.heroes.v1/feature.fury.level-5/9-ferocity-ability
type: feature
---

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 9 ferocity to use.

## Debilitating Strike {data-scc="mcdm.heroes.v1/feature.ability.fury.level-5/debilitating-strike" data-cost="9 Ferocity"}


*You need just one blow to sabotage your target.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 10 + M damage; M < WEAK, [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 14 + M damage; M < AVERAGE, [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 20 + M damage; M < STRONG, [slowed](../../../condition/slowed.md) (save ends)

**Effect:** While [slowed](../../../condition/slowed.md) this way, the target takes 1 damage for every square they move, including from [forced movement](../../../movement/forced-movement.md).

## My Turn! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-5/my-turn" data-cost="9 Ferocity" data-subtype="triggered"}


*You quickly strike back at a foe.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |             **Free [triggered](../../../rule/combat/triggered-action.md)** |
|---------------------------|-------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 The triggering creature** |

**Trigger:** A creature causes you to be [winded](../../../rule/health/winded.md) or [dying](../../../rule/health/dying.md), or damages you while you are [winded](../../../rule/health/winded.md) or [dying](../../../rule/health/dying.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 6 + M damage
- **12-16:** 9 + M damage
- **17+:** 13 + M damage

**Effect:** You can spend a [Recovery](../../../rule/health/recoveries.md).

## Rebounding Storm {data-scc="mcdm.heroes.v1/feature.ability.fury.level-5/rebounding-storm" data-cost="9 Ferocity"}


*You knock around enemies like playthings.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |                 **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 Two creatures or objects** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 9 damage; [push](../../../movement/forced-movement.md) 3
- **12-16:** 14 damage; [push](../../../movement/forced-movement.md) 5
- **17+:** 19 damage; [push](../../../movement/forced-movement.md) 7

**Effect:** When a target would end this [forced movement](../../../movement/forced-movement.md) by colliding with a creature or object, they take damage as usual, then are [pushed](../../../movement/forced-movement.md) the remaining [distance](../../../rule/combat/distance.md) away from the creature or object in the direction they came from. As long as [forced movement](../../../movement/forced-movement.md) remains, this effect continues if the target collides with another creature or object.

## To Stone! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-5/to-stone" data-cost="9 Ferocity"}


*You channel the Primordial Chaos into blows that petrify your foe... literally.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                   | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 9 + M damage; M < WEAK, [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 13 + M damage; M < AVERAGE, [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 18 + M damage; M < STRONG, [restrained](../../../condition/restrained.md) (save ends)

**Effect:** While the target is [slowed](../../../condition/slowed.md) this way, any other effect that would make the target [slowed](../../../condition/slowed.md) instead makes them [restrained](../../../condition/restrained.md) by this ability. Additionally, a creature who fails the [saving throw](../../../rule/general/saving-throw.md) while [restrained](../../../condition/restrained.md) this way is petrified until they are given a [supernatural](../../../rule/general/supernatural.md) cure or you choose to reverse the effect (no action required).
