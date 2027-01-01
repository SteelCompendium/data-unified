---
class: fury
effects:
    - effect: Your [primordial aspect](primordial-aspect.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Aspect [Triggered Actions](../../../rule/combat/triggered-action.md) table.
    - effect: |-
        ###### Aspect Triggered Actions Table

        | Aspect                   | [Triggered Action](../../../rule/combat/triggered-action.md)   |
        |--------------------------|--------------------|
        | Berserker                | [Lines of Force](../../ability/fury/level-1/lines-of-force.md)     |
        | Reaver                   | [Unearthly Reflexes](../../ability/fury/level-1/unearthly-reflexes.md) |
        | Stormwight               | [Furious Change](../../ability/fury/level-1/furious-change.md)     |
level: "1"
name: Aspect Triggered Action
scc: mcdm.heroes.v1/feature.fury.level-1/aspect-triggered-action
type: feature
---

Your [primordial aspect](primordial-aspect.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Aspect [Triggered Actions](../../../rule/combat/triggered-action.md) table.

### Aspect Triggered Actions Table

| Aspect                   | [Triggered Action](../../../rule/combat/triggered-action.md)   |
|--------------------------|--------------------|
| Berserker                | [Lines of Force](../../ability/fury/level-1/lines-of-force.md)     |
| Reaver                   | [Unearthly Reflexes](../../ability/fury/level-1/unearthly-reflexes.md) |
| Stormwight               | [Furious Change](../../ability/fury/level-1/furious-change.md)     |

### Furious Change {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/furious-change" data-subclass="stormwight" data-subtype="triggered"}


*In your anger, you revert to a more bestial form.*

| **-**       | **[Triggered](../../../rule/combat/triggered-action.md)** |
|-------------|--------------:|
| **📏 Self** |   **🎯 Self** |

**Trigger:** You lose [Stamina](../../../rule/health/stamina.md) and are not [dying](../../../rule/health/dying.md).

**Effect:** You gain [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to your [Might](../../../rule/character/might.md) score and can enter your [animal form](../stormwight-kits/aspect-benefits-and-animal-form.md) or hybrid form.

**Spend 1 Ferocity:** If you are not [dying](../../../rule/health/dying.md), you can spend a [Recovery](../../../rule/health/recoveries.md).

### Lines of Force {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/lines-of-force" data-subclass="berserker" data-subtype="triggered"}


*You redirect the energy of motion.*

| **Magic, [Melee](../../../rule/combat/melee.md)** |               **[Triggered](../../../rule/combat/triggered-action.md)** |
|------------------|----------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**   | **🎯 Self or one creature** |

**Trigger:** The target would be [force moved](../../../movement/forced-movement.md).

**Effect:** You can select a new target of the same [size](../../../rule/character/size.md) or smaller within [distance](../../../rule/combat/distance.md) to be force moved instead. You become the source of the [forced movement](../../../movement/forced-movement.md), determine the new target's destination, and can [push](../../../movement/forced-movement.md) the target instead of using the original [forced movement](../../../movement/forced-movement.md) type. Additionally, the [forced movement](../../../movement/forced-movement.md) [distance](../../../rule/combat/distance.md) gains a [bonus](../../../rule/dice/bonuses-and-penalties.md) equal to your [Might](../../../rule/character/might.md) score.

**Spend 1 Ferocity:** The [forced movement](../../../movement/forced-movement.md) [distance](../../../rule/combat/distance.md) gains a [bonus](../../../rule/dice/bonuses-and-penalties.md) equal to twice your [Might](../../../rule/character/might.md) score instead.

### Unearthly Reflexes {data-scc="mcdm.heroes.v1/feature.ability.fury.level-1/unearthly-reflexes" data-subclass="reaver" data-subtype="triggered"}


*You are as elusive as a hummingbird.*

| **-**       | **[Triggered](../../../rule/combat/triggered-action.md)** |
|-------------|--------------:|
| **📏 Self** |    **🎯 Self** |

**Trigger:** You take damage.

**Effect:** You take half the damage from the triggering effect and can [shift](../../../movement/shifting.md) up to a number of squares equal to your [Agility](../../../rule/character/agility.md) score.

**Spend 1 Ferocity:** If the damage has any [potency](../../../rule/character/potency.md) effects associated with it, the [potency](../../../rule/character/potency.md) is reduced by 1 for you.
