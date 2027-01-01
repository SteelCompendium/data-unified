---
class: elementalist
effects:
    - effect: Your [elemental specialization](elemental-specialization.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Specialization [Triggered Actions](../../../rule/combat/triggered-action.md) table.
    - effect: |-
        ###### Elemental Specialization Triggered Actions Table

        | Specialization  | [Triggered Action](../../../rule/combat/triggered-action.md)          |
        |-----------------|---------------------------|
        | Earth           | [Skin Like Castle Walls](../../ability/elementalist/level-1/skin-like-castle-walls.md)    |
        | Fire            | [Explosive Assistance](../../ability/elementalist/level-1/explosive-assistance.md)      |
        | Green           | [Breath of Dawn Remembered](../../ability/elementalist/level-1/breath-of-dawn-remembered.md) |
        | Void            | [Subtle Relocation](../../ability/elementalist/level-1/subtle-relocation.md)         |
level: "1"
name: Specialization Triggered Action
scc: mcdm.heroes.v1/feature.elementalist.level-1/specialization-triggered-action
type: feature
---

Your [elemental specialization](elemental-specialization.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Specialization [Triggered Actions](../../../rule/combat/triggered-action.md) table.

### Elemental Specialization Triggered Actions Table

| Specialization  | [Triggered Action](../../../rule/combat/triggered-action.md)          |
|-----------------|---------------------------|
| Earth           | [Skin Like Castle Walls](../../ability/elementalist/level-1/skin-like-castle-walls.md)    |
| Fire            | [Explosive Assistance](../../ability/elementalist/level-1/explosive-assistance.md)      |
| Green           | [Breath of Dawn Remembered](../../ability/elementalist/level-1/breath-of-dawn-remembered.md) |
| Void            | [Subtle Relocation](../../ability/elementalist/level-1/subtle-relocation.md)         |

### Breath of Dawn Remembered {data-scc="mcdm.heroes.v1/feature.ability.elementalist.level-1/breath-of-dawn-remembered" data-subclass="green" data-subtype="triggered"}


*The power you channel grants the ability to get back in the fight.*

| **Green, Magic, [Ranged](../../../rule/combat/ranged.md)**          |           **[Triggered](../../../rule/combat/triggered-action.md)** |
|-----------------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                  | **🎯 Self or one ally** |

**Trigger:** The target starts their [turn](../../../rule/combat/turn.md) or takes damage.

**Effect:** The target can spend a [Recovery](../../../rule/health/recoveries.md).

**Spend 1+ Essence:** The target can spend an additional [Recovery](../../../rule/health/recoveries.md) for each essence spent.

### Explosive Assistance {data-scc="mcdm.heroes.v1/feature.ability.elementalist.level-1/explosive-assistance" data-subclass="fire" data-subtype="triggered"}


*You add a little magic to an ally's aggression at just the right time.*

| **Fire, Magic, [Ranged](../../../rule/combat/ranged.md)**  |           **[Triggered](../../../rule/combat/triggered-action.md)** |
|--------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**         | **🎯 Self or one ally** |

**Trigger:** The target [force moves](../../../movement/forced-movement.md) a creature or object. 

**Effect:** The [forced movement](../../../movement/forced-movement.md) [distance](../../../rule/combat/distance.md) gains a [bonus](../../../rule/dice/bonuses-and-penalties.md) equal to your [Reason](../../../rule/character/reason.md) score.

**Spend 1 Essence:** The [forced movement](../../../movement/forced-movement.md) [distance](../../../rule/combat/distance.md) gains a [bonus](../../../rule/dice/bonuses-and-penalties.md) equal to twice your [Reason](../../../rule/character/reason.md) score instead.

### Skin Like Castle Walls {data-scc="mcdm.heroes.v1/feature.ability.elementalist.level-1/skin-like-castle-walls" data-subclass="earth" data-subtype="triggered"}


*You cover yourself or an ally in protective stone.*

| **Earth, Magic, [Ranged](../../../rule/combat/ranged.md)**  |           **[Triggered](../../../rule/combat/triggered-action.md)** |
|---------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**          | **🎯 Self or one ally** |

**Trigger:** The target takes damage.

**Effect:** The target takes half the damage.

**Spend 1 Essence:** If the damage has any [potency](../../../rule/character/potency.md) effects associated with it, the [potency](../../../rule/character/potency.md) is reduced by 1 for the target.

### Subtle Relocation {data-scc="mcdm.heroes.v1/feature.ability.elementalist.level-1/subtle-relocation" data-subclass="void" data-subtype="triggered"}


*You call on the void to swallow and spit out an ally.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), Void**  |           **[Triggered](../../../rule/combat/triggered-action.md)** |
|--------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**         | **🎯 Self or one ally** |

**Trigger:** The target starts their [turn](../../../rule/combat/turn.md), moves, or is [force moved](../../../movement/forced-movement.md). 

**Effect:** You [teleport](../../../movement/teleport.md) the target up to a number of squares equal to your [Reason](../../../rule/character/reason.md) score. If the target moves to trigger this ability, you can [teleport](../../../movement/teleport.md) them at any point during the move.

**Spend 1 Essence:** You [teleport](../../../movement/teleport.md) the target up to a number of squares equal to twice your [Reason](../../../rule/character/reason.md) score instead.
