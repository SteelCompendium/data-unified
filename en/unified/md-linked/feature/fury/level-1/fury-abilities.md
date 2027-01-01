---
class: fury
effects:
    - effect: You specialize in dealing massive damage on the battlefield, and have mastered unique martial abilities that allow you to strike hard and keep moving.
    - effect: |-
        ##### Signature Ability

        Choose one [signature ability](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [To the Death](../../ability/fury/level-1/to-the-death.md)!)
    - effect: |-
        ##### Heroic Abilities

        You fight with an array of [heroic abilities](../../../rule/general/heroic-ability.md), all of which cost ferocity to fuel them.
    - effect: |-
        ###### 3-Ferocity Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 ferocity to use. (*Quick Build:* Back!)
    - effect: |-
        ###### 5-Ferocity Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 ferocity to use. (*Quick Build:* [Blood for Blood](../../ability/fury/level-1/blood-for-blood.md)!)
level: "1"
name: Fury Abilities
scc: mcdm.heroes.v1/feature.fury.level-1/fury-abilities
type: feature
---

You specialize in dealing massive damage on the battlefield, and have mastered unique martial abilities that allow you to strike hard and keep moving.

## Signature Ability

Choose one [signature ability](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [To the Death](../../ability/fury/level-1/to-the-death.md)!)

### Brutal Slam {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/brutal-slam" data-subtype="signature"}


*The heavy impact of your weapon attacks drives your foes ever back.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |                **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|-------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            |  **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage; [push](../../../movement/forced-movement.md) 1
- **12-16:** 6 + M damage; [push](../../../movement/forced-movement.md) 2
- **17+:** 9 + M damage; [push](../../../movement/forced-movement.md) 4

### Hit and Run {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/hit-and-run" data-subtype="signature"}


*Staying in constant motion helps you slip out of reach after a brutal assault.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 2 + M damage
- **12-16:** 5 + M damage
- **17+:** 7 + M damage; A < STRONG, [slowed](../../../condition/slowed.md) (save ends)

**Effect:** You can [shift](../../../movement/shifting.md) 1 square.

### Impaled! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/impaled" data-subtype="signature"}


*You skewer your enemy like a boar upon a spit.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |                             **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature of your [size](../../../rule/character/size.md) or smaller** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 2 + M damage; M < WEAK, [grabbed](../../../condition/grabbed.md)
- **12-16:** 5 + M damage; M < AVERAGE, [grabbed](../../../condition/grabbed.md)
- **17+:** 7 + M damage; M < STRONG, [grabbed](../../../condition/grabbed.md)

### To the Death! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/to-the-death" data-subtype="signature"}


*Your reckless assault leaves you tactically vulnerable.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage
- **12-16:** 6 + M damage
- **17+:** 9 + M damage

**Effect:** You gain 2 [surges](../../../rule/resource/surge.md), and the target can make an [opportunity attack](../../../rule/combat/opportunity-attack.md) against you as a free [triggered action](../../../rule/combat/triggered-action.md).

## Heroic Abilities

You fight with an array of [heroic abilities](../../../rule/general/heroic-ability.md), all of which cost ferocity to fuel them.

### 3-Ferocity Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 ferocity to use. (*Quick Build:* Back!)

### Back! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/back" data-cost="3 Ferocity"}


*You hew about you with your mighty weapon, hurling enemies backward.*

| **Area, [Melee](../../../rule/combat/melee.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|-------------------------|------------------------------:|
| **📏 1 [burst](../../../rule/combat/burst.md)**          | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 5 damage
- **12-16:** 8 damage; [push](../../../movement/forced-movement.md) 1
- **17+:** 11 damage; [push](../../../movement/forced-movement.md) 3

### Out of the Way! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/out-of-the-way" data-cost="3 Ferocity"}


*Your enemies will clear your path—whether they want to or not.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage; [slide](../../../movement/forced-movement.md) 2
- **12-16:** 5 + M damage; [slide](../../../movement/forced-movement.md) 3
- **17+:** 8 + M damage; [slide](../../../movement/forced-movement.md) 5

**Effect:** When you [slide](../../../movement/forced-movement.md) the target, you can move into any square they leave. If you take damage from an [opportunity attack](../../../rule/combat/opportunity-attack.md) by moving this way, the target takes the same damage.

### Tide of Death {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/tide-of-death" data-cost="3 Ferocity"}


*Teach them the folly of lining up for you.*

| **[Melee](../../../rule/combat/melee.md), Weapon**      | **[Main action](../../../rule/combat/turn.md)** |
|------------------------|----------------:|
| **📏 Self; see below** |     **🎯 Self** |

**Effect:** You move up to your [speed](../../../rule/character/speed.md) in a straight line, and enemy squares are not [difficult terrain](../../../movement/difficult-terrain.md) for this movement. You can end this movement in a creature's space and move them to an [adjacent](../../../rule/combat/adjacent.md) unoccupied space. You make one [power roll](../../../rule/dice/power-roll.md) that targets each enemy whose space you move through.

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 2 damage
- **12-16:** 3 damage
- **17+:** 5 damage

**Effect:** The last target you damage takes extra damage equal to your [Might](../../../rule/character/might.md) score for each [opportunity attack](../../../rule/combat/opportunity-attack.md) you trigger during your move.

### Your Entrails Are Your Extrails! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/your-entrails-are-your-extrails" data-cost="3 Ferocity"}


*Hard for them to fight when they're busy holding in their giblets.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage; M < WEAK, [bleeding](../../../condition/bleeding.md) (save ends)
- **12-16:** 5 + M damage; M < AVERAGE, [bleeding](../../../condition/bleeding.md) (save ends)
- **17+:** 8 + M damage; M < STRONG, [bleeding](../../../condition/bleeding.md) (save ends)

**Effect:** While [bleeding](../../../condition/bleeding.md) this way, the target takes damage equal to your [Might](../../../rule/character/might.md) score at the end of each of your [turns](../../../rule/combat/turn.md).

### 5-Ferocity Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 ferocity to use. (*Quick Build:* [Blood for Blood](../../ability/fury/level-1/blood-for-blood.md)!)

### Blood for Blood! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/blood-for-blood" data-cost="5 Ferocity"}


*See how well they fight after you've bled them dry.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon**   |               **[Main action](../../../rule/combat/turn.md)** |
|-----------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**              | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 4 + M damage; M < WEAK, [bleeding](../../../condition/bleeding.md) and [weakened](../../../condition/weakened.md) (save ends)
- **12-16:** 6 + M damage; M < AVERAGE, [bleeding](../../../condition/bleeding.md) and [weakened](../../../condition/weakened.md) (save ends)
- **17+:** 10 + M damage; M < STRONG, [bleeding](../../../condition/bleeding.md) and [weakened](../../../condition/weakened.md) (save ends)

**Effect:** You can deal 1d6 damage to yourself to deal an extra 1d6 damage to the target.

### Make Peace With Your God! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/make-peace-with-your-god" data-cost="5 Ferocity"}


*Anger is your energy.*

| **-**       | **[Free maneuver](../../../rule/combat/free-maneuver.md)** |
|-------------|------------------:|
| **📏 Self** |       **🎯 Self** |

**Effect:** You gain 1 [surge](../../../rule/resource/surge.md), and the next [ability roll](../../../rule/dice/ability-roll.md) you make this [turn](../../../rule/combat/turn.md) automatically obtains a tier 3 outcome.

### Thunder Roar {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/thunder-roar" data-cost="5 Ferocity"}


*You unleash a howl that hurls your enemies back.*

| **Area, [Melee](../../../rule/combat/melee.md), Weapon**    |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 5 x 1 line within 1** | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 6 damage; [push](../../../movement/forced-movement.md) 2
- **12-16:** 9 damage; [push](../../../movement/forced-movement.md) 4
- **17+:** 13 damage; [push](../../../movement/forced-movement.md) 6

**Effect:** The targets are [force moved](../../../movement/forced-movement.md) one at a time, starting with the target nearest to you, and can be [pushed](../../../movement/forced-movement.md) into other targets in the same line.

### To the Uttermost End {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/to-the-uttermost-end" data-cost="5 Ferocity"}


*You gut your life force to ensure a foe's demise.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 7 + M damage
- **12-16:** 11 + M damage
- **17+:** 16 + M damage

**Spend 1+ Ferocity:** While you are [winded](../../../rule/health/winded.md), this ability deals an extra 1d6 damage for each ferocity spent. While you are [dying](../../../rule/health/dying.md), it deals an extra 1d10 damage for each ferocity spent. In either case, you lose 1d6 [Stamina](../../../rule/health/stamina.md) after making this [strike](../../../rule/combat/strike.md).
