---
class: elementalist
effects:
    - effect: Your [elemental specialization](../level-1/elemental-specialization.md) grants you a feature, as shown on the 2nd-Level [Elemental Specialization](../level-1/elemental-specialization.md) Features table.
    - effect: |-
        ###### 2nd-Level Elemental Specialization Features Table

        | Specialization | Feature                   |
        |----------------|---------------------------|
        | Earth          | [Disciple of Earth](disciple-of-earth.md)         |
        | Fire           | [Disciple of Fire](disciple-of-fire.md)          |
        | Green          | [Disciple of the Green](disciple-of-the-green.md)     |
        | Void           | [There Is No Space Between](../../ability/elementalist/level-2/there-is-no-space-between.md) |
level: "2"
name: 2nd-Level Specialization Feature
scc: mcdm.heroes.v1/feature.elementalist.level-2/2nd-level-specialization-feature
type: feature
---

Your [elemental specialization](../level-1/elemental-specialization.md) grants you a feature, as shown on the 2nd-Level [Elemental Specialization](../level-1/elemental-specialization.md) Features table.

### 2nd-Level Elemental Specialization Features Table

| Specialization | Feature                   |
|----------------|---------------------------|
| Earth          | [Disciple of Earth](disciple-of-earth.md)         |
| Fire           | [Disciple of Fire](disciple-of-fire.md)          |
| Green          | [Disciple of the Green](disciple-of-the-green.md)     |
| Void           | [There Is No Space Between](../../ability/elementalist/level-2/there-is-no-space-between.md) |

## Disciple of Earth {data-scc="mcdm.heroes.v1/feature.elementalist.level-2/disciple-of-earth" data-subclass="earth"}

Your body is strengthened by your mind's connection to the element of permanence. You have a +6 [bonus](../../../rule/dice/bonuses-and-penalties.md) to [Stamina](../../../rule/health/stamina.md), and you gain an additional +3 [bonus](../../../rule/dice/bonuses-and-penalties.md) to [Stamina](../../../rule/health/stamina.md) whenever you gain a level past 2nd.

## Disciple of Fire {data-scc="mcdm.heroes.v1/feature.elementalist.level-2/disciple-of-fire" data-subclass="fire"}

Your connection to fire allows you to protect yourself from it, even as you rip away the protections of others. You have fire immunity equal to 5 plus your level. Additionally, fire damage you deal ignores a target's fire immunity.

At the start of a combat encounter, you gain a number of [surges](../../../rule/resource/surge.md) equal to your [Victories](../../../rule/resource/victories.md). Whenever you spend a [surge](../../../rule/resource/surge.md) to deal extra damage, you can make that damage fire damage.

## Disciple of the Green {data-scc="mcdm.heroes.v1/feature.elementalist.level-2/disciple-of-the-green"}

You can use a maneuver to shapeshift into a type of creature on the Green Animal Forms table. While in animal form, you can speak, and you use your [Reason](../../../rule/character/reason.md) score to make [melee](../../../rule/combat/melee.md) [free strikes](../../common/main-actions/free-strike.md). Your statistics stay the same except as noted on the table.

Each form has a prerequisite level that you must attain before you can adopt it. Some animal forms grant you [temporary Stamina](../../../rule/health/temporary-stamina.md). You lose this [temporary Stamina](../../../rule/health/temporary-stamina.md) when you revert back to your true form.

You choose a specific animal and appearance while in animal form. For example, if you become a rodent, you might become a mouse, a rat, a shrew, or any other [size](../../../rule/character/size.md) 1T animal who fits the rodent type. When you take on an animal form, your equipment either melds into your new form or falls undamaged to the ground (your choice). When you return to your true form, any melded gear reappears on your person.

You can revert back to your true form as a maneuver. You can't enter an animal form unless you are in your true form. When you are [dying](../../../rule/health/dying.md), you revert to your true form and can't turn back into an animal until you are no longer [dying](../../../rule/health/dying.md).

### Green Animal Forms Table

| Animal Type         | Level | [Temporary Stamina](../../../rule/health/temporary-stamina.md) | [Speed](../../../rule/character/speed.md)         | [Size](../../../rule/character/size.md) | [Stability](../../../rule/character/stability.md) [Bonus](../../../rule/dice/bonuses-and-penalties.md) | [Melee](../../../rule/combat/melee.md) Damage [Bonus](../../../rule/dice/bonuses-and-penalties.md) | Special                                                                                                                                                                                                                                                                         |
|---------------------|-------|-------------------|---------------|------|-----------------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Canine              | 2nd   | 5                 | 7             | 1M   | +0              | +1/+1/+1           | You gain an [edge](../../../rule/dice/edge.md) on [tests](../../../rule/test/test.md) that involve smell.                                                                                                                                                                                                                                   |
| Fish                | 2nd   | 0                 | 5 (swim only) | 1T   | +0              | +0/+0/+0           | You can breathe in water but can't breathe outside of it.                                                                                                                                                                                                                       |
| Rodent              | 2nd   | 0                 | 5 (climb)     | 1T   | +0              | +0/+0/+0           | You gain an [edge](../../../rule/dice/edge.md) on [tests](../../../rule/test/test.md) that involve smell.                                                                                                                                                                                                                                   |
| Bird                | 3rd   | 0                 | 5 ([fly](../../../movement/fly.md))       | 1T   | +0              | +0/+0/+0           | -                                                                                                                                                                                                                                                                               |
| Great cat           | 3rd   | 5                 | 6 (climb)     | 2    | +0              | +1/+1/+1           | As a maneuver, you can jump up to 3 squares in any direction. If you land on an enemy of your [size](../../../rule/character/size.md) or smaller, that enemy is [knocked prone](../../../condition/prone.md), and you can make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) against them (no action required).                                                       |
| Giant frog          | 4th   | 5                 | 5 (swim)      | 2    | +0              | +0/+0/+0           | Your [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) has a [distance](../../../rule/combat/distance.md) of [melee](../../../rule/combat/melee.md) 3. When you take the Advance move action, you can high jump or long jump up to half your [speed](../../../rule/character/speed.md). This jump can allow you to move more squares than your [speed](../../../rule/character/speed.md).                                                              |
| Horse               | 4th   | 5                 | 8             | 2    | +1              | +0/+0/+0           | You can use the [Charge](../../common/main-actions/charge.md) main action as a maneuver. You can't use two Charge main actions on the same [turn](../../../rule/combat/turn.md).                                                                                                                                                                    |
| Mohler              | 4th   | 0                 | 7 ([burrow](../../../movement/burrow.md))    | 1S   | +1              | +0/+0/+0           | Your [melee](../../../rule/combat/melee.md) [distance](../../../rule/combat/distance.md) gains a +1 [bonus](../../../rule/dice/bonuses-and-penalties.md).                                                                                                                                                                                                                                           |
| Bear                | 5th   | 10                | 5 (climb)     | 2    | +1              | +2/+2/+2           | Your [melee](../../../rule/combat/melee.md) [distance](../../../rule/combat/distance.md) gains a +1 [bonus](../../../rule/dice/bonuses-and-penalties.md).                                                                                                                                                                                                                                           |
| Giant bird          | 5th   | 0                 | 7 ([fly](../../../movement/fly.md))       | 2    | +0              | +1/+1/+1           | After making a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md), you can [shift](../../../movement/shifting.md) up to 3 squares as a free [triggered action](../../../rule/combat/triggered-action.md).                                                                                                                                                                                  |
| Giant salamander | 6th   | 5                 | 5             | 1L   | +3              | +2/+2/+2           | Your [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) deals fire damage. Additionally, you have fire immunity 3.                                                                                                                                                                                            |
| Giant spider        | 6th   | 0                 | 5 (climb)     | 2    | +0              | +0/+1/+2           | You have a double [edge](../../../rule/dice/edge.md) on [melee](../../../rule/combat/melee.md) [free strikes](../../common/main-actions/free-strike.md) against creatures you are hidden from.                                                                                                                                                                                          |
| Giant snake         | 7th   | 5                 | 5             | 3    | +0              | +0/+1/+2           | Whenever you obtain a tier 2 or tier 3 outcome on a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md), you can automatically grab the target. While [grabbed](../../../condition/grabbed.md) this way, the target takes 2 damage at the start of each of their [turns](../../../rule/combat/turn.md).                                                                      |
| Kangaroo            | 7th   | 0                 | 7             | 1L   | +1              | +0/+0/+4           | When you score a [critical hit](../../../rule/combat/critical-hit.md) with a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md), the target is [dazed](../../../condition/dazed.md) (save ends). When you take the [Advance](../../common/move-actions/advance.md) move action, you can high jump or long jump up to half your [speed](../../../rule/character/speed.md). This jump can allow you to move more squares than your [speed](../../../rule/character/speed.md).                    |
| Spiny armadillo     | 7th   | 10                | 5             | 1M   | +2              | +0/+0/+0           | Whenever you take damage from an [adjacent](../../../rule/combat/adjacent.md) creature's [melee](../../../rule/combat/melee.md) ability, that creature takes 3 damage.                                                                                                                                                                            |
| Ostrich             | 8th   | 0                 | 10            | 2    | +0              | +1/+1/+1           | Your movement does not provoke [opportunity attacks](../../../rule/combat/opportunity-attack.md).                                                                                                                                                                                                                             |
| Shark               | 8th   | 0                 | 8 (swim only) | 2    | +0              | +2/+2/+2           | You can breathe in water but can't breathe outside of it. Additionally, you gain an [edge](../../../rule/dice/edge.md) on [strikes](../../../rule/combat/strike.md) against targets who are [bleeding](../../../condition/bleeding.md) or [winded](../../../rule/health/winded.md).                                                                                                                              |
| Giant octopus       | 9th   | 5                 | 5 (swim)      | 3    | +2              | +0/+0/+0           | You can breathe in water. Additionally, you can target two creatures or objects with your [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md). Whenever you obtain a tier 2 or tier 3 outcome on a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md), you can automatically grab the target. You can have up to eight creatures [grabbed](../../../condition/grabbed.md). |
| Rhinoceros          | 9th   | 10                | 8             | 2    | +5              | +2/+2/+2           | Whenever you make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) as part of the Charge action, that strike gains an [edge](../../../rule/dice/edge.md).                                                                                                                                                                               |
| King terror lizard  | 10th  | 20                | 5             | 4    | +3              | +2/+2/+2           | Your [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) is a 1 [burst](../../../rule/combat/burst.md) with the Area and Strike keywords.                                                                                                                                                                                                          |

## There Is No Space Between {data-scc="mcdm.heroes.v1/feature.elementalist.level-2/there-is-no-space-between" data-subclass="void"}

You have the following ability.

### There Is No Space Between {data-scc="mcdm.heroes.v1/feature.ability.elementalist.level-2/there-is-no-space-between" data-subclass="void"}


*Knowledge of the mystery reveals that two spaces are the same space.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), Void** |   **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------------|---------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**        | **🎯 Special** |

**Effect:** You open two [size](../../../rule/character/size.md) 1 portals in unoccupied spaces within [distance](../../../rule/combat/distance.md), which last until you move beyond [distance](../../../rule/combat/distance.md) from any portal, end the effect as a maneuver, or are [dying](../../../rule/health/dying.md). Each portal must be placed at a height of no more than 1 square above the ground. When you or any ally touch a portal, that creature can choose to be instantly [teleported](../../../movement/teleport.md) to an unoccupied space of their choice [adjacent](../../../rule/combat/adjacent.md) to the other portal. If an enemy is force moved into a portal, their [forced movement](../../../movement/forced-movement.md) ends and they emerge from the other portal in an unoccupied space chosen by the creature who force moved them.

At the start of each of your [turns](../../../rule/combat/turn.md) while the portals are active, you can open a new portal connected to the others. If three or more portals are present, you and your allies choose which portal to emerge from when entering a portal, and a creature who [force moves](../../../movement/forced-movement.md) an enemy into a portal chooses that enemy's destination portal.
