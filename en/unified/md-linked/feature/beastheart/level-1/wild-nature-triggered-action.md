---
class: beastheart
effects:
    - effect: Your [wild nature](wild-nature.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Wild Nature [Triggered Actions](../../../rule/combat/triggered-action.md) table. Each [triggered action](../../../rule/combat/triggered-action.md) can be used by either you or your companion.
    - effect: |-
        | Wild Nature | [Triggered Action](../../../rule/combat/triggered-action.md)                                                                                   |
        |-------------|----------------------------------------------------------------------------------------------------|
        | Guardian    | [The Pack Defends](../../ability/beastheart/level-1/the-pack-defends.md)     |
        | Prowler     | [Shadow in the Mist](../../ability/beastheart/level-1/shadow-in-the-mist.md) |
        | Punisher    | [Thunderclap](../../ability/beastheart/level-1/thunderclap.md)               |
        | Spark       | [Pyre](../../ability/beastheart/level-1/pyre.md)                             |
level: "1"
name: Wild Nature Triggered Action
scc: mcdm.beastheart.v1/feature.beastheart.level-1/wild-nature-triggered-action
type: feature
---

Your [wild nature](wild-nature.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Wild Nature [Triggered Actions](../../../rule/combat/triggered-action.md) table. Each [triggered action](../../../rule/combat/triggered-action.md) can be used by either you or your companion.

| Wild Nature | [Triggered Action](../../../rule/combat/triggered-action.md)                                                                                   |
|-------------|----------------------------------------------------------------------------------------------------|
| Guardian    | [The Pack Defends](../../ability/beastheart/level-1/the-pack-defends.md)     |
| Prowler     | [Shadow in the Mist](../../ability/beastheart/level-1/shadow-in-the-mist.md) |
| Punisher    | [Thunderclap](../../ability/beastheart/level-1/thunderclap.md)               |
| Spark       | [Pyre](../../ability/beastheart/level-1/pyre.md)                             |

### Pyre {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/pyre" data-subclass="spark"}

*You burn to ash before your foes' eyes.*

| **Magic**   | **[Triggered Action](../../../rule/combat/triggered-action.md)** |
|-------------|---------------------:|
| **📏 Self** |          **🎯 Self** |

**Trigger:** You take damage.

**Effect:** You take half the damage and [teleport](../../../movement/teleport.md) up to 5 squares.

**Spend 1 Ferocity:** When you [teleport](../../../movement/teleport.md) this way, each enemy [adjacent](../../../rule/combat/adjacent.md) to your original space takes lightning or fire damage (your choice) equal to your [Intuition](../../../rule/character/intuition.md) score.

### Shadow in the Mist {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/shadow-in-the-mist" data-subclass="prowler"}

*While everyone's eyes are drawn to your foe, you wreathe yourself in obscuring mist.*

| **Magic**   | **[Triggered Action](../../../rule/combat/triggered-action.md)** |
|-------------|---------------------:|
| **📏 Self** |          **🎯 Self** |

**Trigger:** An enemy within 10 squares deals damage to a creature other than you.

**Effect:** You become invisible until the end of your next [turn](../../../rule/combat/turn.md) or you deal damage. You can then use the [Hide](../../common/maneuvers/hide.md) maneuver even if you are observed and can move up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score before or after using that maneuver.

**Spend 1 Ferocity:** You can move up to a number of squares equal to twice your [Intuition](../../../rule/character/intuition.md) score and ignore [difficult terrain](../../../movement/difficult-terrain.md) during this movement.

### The Pack Defends {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/the-pack-defends" data-subclass="guardian"}

*You siphon away the pain and endure it yourself.*

| **Magic**      | **[Triggered Action](../../../rule/combat/triggered-action.md)** |
|----------------|---------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1** |      **🎯 One ally** |

**Trigger:** The target takes damage.

**Effect:** The target takes half the damage.

**Spend 1 Ferocity:** You spend a [Recovery](../../../rule/health/recoveries.md) without regaining [Stamina](../../../rule/health/stamina.md), and the target regains [Stamina](../../../rule/health/stamina.md) equal to your [recovery value](../../../rule/health/recoveries.md).

### Thunderclap {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/thunderclap" data-subclass="punisher"}

*The force of your counterattack cracks the air.*

| **[Melee](../../../rule/combat/melee.md), Weapon** | **[Triggered Action](../../../rule/combat/triggered-action.md)** |
|-------------------|---------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**    | **🎯 One enemy**     |

**Trigger:** The target deals damage to a creature.

**Effect:** You deal sonic damage equal to your [Might](../../../rule/character/might.md) score to the target and [push](../../../movement/forced-movement.md) them up to a number of squares equal to 1 + your [Might](../../../rule/character/might.md) score. If this [forced movement](../../../movement/forced-movement.md) [pushes](../../../movement/forced-movement.md) the target away from the creature they damaged, the creature takes half the triggering damage.

**Spend 1 Ferocity:** The [forced movement](../../../movement/forced-movement.md) [distance](../../../rule/combat/distance.md) is doubled.

### Kit {data-scc="mcdm.beastheart.v1/feature.beastheart.level-1/kit"}

You can use and gain the benefits of a kit. See the [Kits](../../../chapter/kits.md) chapter of Draw Steel: Heroes for more information.

You and your companion both gain the benefits of the kit, with the following exceptions:

- Only you can use the kit's [signature ability](../../../rule/combat/signature-ability.md), not your companion.
- Your companion is always armed to the teeth. When choosing or changing a kit, your companion can choose between the [melee](../../../rule/combat/melee.md) damage [bonus](../../../rule/dice/bonuses-and-penalties.md) provided by the kit (if any) or a [melee](../../../rule/combat/melee.md) damage [bonus](../../../rule/dice/bonuses-and-penalties.md) of +0/+0/+4.

### Beasthearts and Magic Treasure {data-scc="mcdm.beastheart.v1/feature.beastheart.level-1/beasthearts-and-magic-treasure"}

#### Consumables

Your companion can't use every [consumable](../../../rule/treasure/consumable.md), but with your help, they can benefit from an edible or drinkable [consumable](../../../rule/treasure/consumable.md), such as a [Healing Potion](../../../treasure/1st-echelon/consumable/healing-potion.md). While using a kit, your companion can also benefit from a [consumable](../../../rule/treasure/consumable.md) that enhances a weapon, such as a [Lachomp Tooth](../../../treasure/1st-echelon/consumable/lachomp-tooth.md). When you use one of these kinds of [consumables](../../../rule/treasure/consumable.md) while you are [adjacent](../../../rule/combat/adjacent.md) to your companion, you can grant the benefit to your companion instead of yourself. You must take the action type required to use the [consumable](../../../rule/treasure/consumable.md); no action is required of your companion.

#### Trinkets

Your companion can't use [trinkets](../../../rule/treasure/trinket.md) that are designed to be worn by bipeds (such as cloaks, masks, and hats) or require words or gestures to activate. However, your companion can benefit from one necklace, pendant, collar, or other [trinket](../../../rule/treasure/trinket.md) with the Neck keyword that doesn't require any action to activate, such as a [Necklace of the Bayou](../../../treasure/2nd-echelon/trinket/necklace-of-the-bayou.md) or one of the new magic [trinkets](../../../rule/treasure/trinket.md) presented in this document.

You companion doesn't need to wear their [trinket](../../../rule/treasure/trinket.md) around their neck: a [condor](../../../monster/companion/beastheart/statblock/condor.md) might wear a necklace wrapped around a talon, and a gelatinous sphere might carry it suspended inside their body!

#### Leveled Items

Although your companion can't wield a sword, they can benefit from a magic blade! When you wield and gain the benefits of a leveled weapon, armor, [implement](../../../rule/treasure/implement.md), or other item, your companion gains those same benefits as if they were wielding the treasure.
