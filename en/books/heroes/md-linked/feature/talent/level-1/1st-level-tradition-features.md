---
class: talent
effects:
    - effect: Your [talent tradition](talent-tradition.md) grants you two features, as shown on the 1st-Level Tradition Features table.
    - effect: |-
        ###### 1st-Level Tradition Features Table

        | Tradition   | Features                         |
        |-------------|----------------------------------|
        | Chronopathy | [Accelerate](../../ability/talent/level-1/accelerate.md), Again                |
        | Telekinesis | [Minor Telekinesis](../../ability/talent/level-1/minor-telekinesis.md), [Repel](../../ability/talent/level-1/repel.md)         |
        | Telepathy   | [Feedback Loop](../../ability/talent/level-1/feedback-loop.md), [Remote Assistance](../../ability/talent/level-1/remote-assistance.md) |
level: "1"
name: 1st-Level Tradition Features
scc: mcdm.heroes.v1/feature.talent.level-1/1st-level-tradition-features
type: feature
---

Your [talent tradition](talent-tradition.md) grants you two features, as shown on the 1st-Level Tradition Features table.

### 1st-Level Tradition Features Table

| Tradition   | Features                         |
|-------------|----------------------------------|
| Chronopathy | [Accelerate](../../ability/talent/level-1/accelerate.md), Again                |
| Telekinesis | [Minor Telekinesis](../../ability/talent/level-1/minor-telekinesis.md), [Repel](../../ability/talent/level-1/repel.md)         |
| Telepathy   | [Feedback Loop](../../ability/talent/level-1/feedback-loop.md), [Remote Assistance](../../ability/talent/level-1/remote-assistance.md) |

## Accelerate {data-scc="mcdm.heroes.v1/feature.talent.level-1/accelerate" data-subclass="chronopathy"}

You have the following ability.

### Accelerate {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/accelerate" data-subclass="chronopathy"}


*To your ally, it seems as though the world has slowed down.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |                **[Maneuver](../../../rule/combat/turn.md)** |
|---------------------|----------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 Self or one creature** |

**Effect:** The target shifts up to a number of squares equal to your [Reason](../../../rule/character/reason.md) score.

**Spend 2 Clarity:** The target can use a maneuver.

## Again {data-scc="mcdm.heroes.v1/feature.talent.level-1/again" data-subclass="chronopathy"}

You have the following ability.

### Again {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/again" data-subclass="chronopathy" data-subtype="triggered"}


*You step back a split second to see if things play out a little differently.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |               **[Triggered](../../../rule/combat/triggered-action.md)** |
|---------------------|----------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 Self or one creature** |

**Trigger:** The target makes an [ability roll](../../../rule/dice/ability-roll.md).

**Effect:** You can use this ability after seeing the result of the triggering roll. The target must reroll the [power roll](../../../rule/dice/power-roll.md) and use the new roll.

## Feedback Loop {data-scc="mcdm.heroes.v1/feature.talent.level-1/feedback-loop" data-subclass="telepathy"}

You have the following ability.

### Feedback Loop {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/feedback-loop" data-subclass="telepathy" data-subtype="triggered"}


*Creating a brief psychic link between an enemy and their target gives that foe a taste of their own medicine.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |       **[Triggered](../../../rule/combat/triggered-action.md)** |
|---------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 One creature** |

**Trigger:** The target deals damage to an ally.

**Effect:** The target takes psychic damage equal to half the triggering damage.

## Minor Telekinesis {data-scc="mcdm.heroes.v1/feature.talent.level-1/minor-telekinesis" data-subclass="telekinesis"}

You have the following ability.

### Minor Telekinesis {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/minor-telekinesis" data-subclass="telekinesis"}


*Wisps of psychic energy ripple visibly from your brain as you force the target to move using only your mind.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |                                 **[Maneuver](../../../rule/combat/turn.md)** |
|---------------------|---------------------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 Self or one [size](../../../rule/character/size.md) 1 creature or object** |

**Effect:** You [slide](../../../movement/forced-movement.md) the target up to a number of squares equal to your [Reason](../../../rule/character/reason.md) score.

**Spend 2+ Clarity:** The size of the creature or object you can target increases by 1 for every 2 clarity spent.

**Spend 3 Clarity:** You can vertical [slide](../../../movement/forced-movement.md) the target.

## Remote Assistance {data-scc="mcdm.heroes.v1/feature.talent.level-1/remote-assistance" data-subclass="telepathy"}

You have the following ability.

### Remote Assistance {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/remote-assistance" data-subclass="telepathy"}


*An ally gains the benefit of your intellect.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |                  **[Maneuver](../../../rule/combat/turn.md)** |
|---------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 One creature or object** |


**Effect:** The next [ability roll](../../../rule/dice/ability-roll.md) an ally makes against the target before the start of your next [turn](../../../rule/combat/turn.md) gains an [edge](../../../rule/dice/edge.md).

**Spend 1 Clarity:** You target one additional creature or object.

## Repel {data-scc="mcdm.heroes.v1/feature.talent.level-1/repel" data-subclass="telekinesis"}

You have the following ability.

### Repel {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/repel" data-subclass="telekinesis" data-subtype="triggered"}


*They aren't going anywhere, but you might!*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |           **[Triggered](../../../rule/combat/triggered-action.md)** |
|---------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 Self or one ally** |

**Trigger:** The target takes damage or is [force moved](../../../movement/forced-movement.md).

**Effect:** The target takes half the triggering damage, or the [distance](../../../rule/combat/distance.md) of the triggering [forced movement](../../../movement/forced-movement.md) is reduced by a number of squares equal to your [Reason](../../../rule/character/reason.md) score. If the target took damage and was force moved, you choose the effect. If the [forced movement](../../../movement/forced-movement.md) is reduced to 0 squares, the target can [push](../../../movement/forced-movement.md) the source of the [forced movement](../../../movement/forced-movement.md) a number of squares equal to your [Reason](../../../rule/character/reason.md) score.
