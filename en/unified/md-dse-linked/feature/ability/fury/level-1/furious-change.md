---
action_type: '[Triggered](../../../../rule/combat/triggered-action.md)'
class: fury
distance: Self
effects:
    - effect: You gain [temporary Stamina](../../../../rule/health/temporary-stamina.md) equal to your [Might](../../../../rule/character/might.md) score and can enter your [animal form](../../../fury/stormwight-kits/aspect-benefits-and-animal-form.md) or hybrid form.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: If you are not [dying](../../../../rule/health/dying.md), you can spend a [Recovery](../../../../rule/health/recoveries.md).
feature_type: ability
file_basename: furious-change
file_dpath: feature/ability/fury/level-1
flavor: In your anger, you revert to a more bestial form.
item_id: furious-change
item_name: Furious Change
level: "1"
name: Furious Change
scc: mcdm.heroes.v1/feature.ability.fury.level-1/furious-change
source: mcdm.heroes.v1
subclass: stormwight
subtype: triggered
target: Self
trigger: You lose [Stamina](../../../../rule/health/stamina.md) and are not [dying](../../../../rule/health/dying.md).
type: ability
---

```ds-feature
distance: Self
effects:
    - effect: You gain [temporary Stamina](../../../../rule/health/temporary-stamina.md) equal to your [Might](../../../../rule/character/might.md) score and can enter your [animal form](../../../fury/stormwight-kits/aspect-benefits-and-animal-form.md) or hybrid form.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: If you are not [dying](../../../../rule/health/dying.md), you can spend a [Recovery](../../../../rule/health/recoveries.md).
feature_type: ability
flavor: In your anger, you revert to a more bestial form.
metadata:
    action_type: '[Triggered](../../../../rule/combat/triggered-action.md)'
    class: fury
    distance: Self
    effects:
        - effect: You gain [temporary Stamina](../../../../rule/health/temporary-stamina.md) equal to your [Might](../../../../rule/character/might.md) score and can enter your [animal form](../../../fury/stormwight-kits/aspect-benefits-and-animal-form.md) or hybrid form.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: If you are not [dying](../../../../rule/health/dying.md), you can spend a [Recovery](../../../../rule/health/recoveries.md).
    flavor: In your anger, you revert to a more bestial form.
    level: "1"
    name: Furious Change
    scc: mcdm.heroes.v1/feature.ability.fury.level-1/furious-change
    subclass: stormwight
    subtype: triggered
    target: Self
    trigger: You lose [Stamina](../../../../rule/health/stamina.md) and are not [dying](../../../../rule/health/dying.md).
    type: ability
name: Furious Change
target: Self
trigger: You lose [Stamina](../../../../rule/health/stamina.md) and are not [dying](../../../../rule/health/dying.md).
type: feature
usage: '[Triggered](../../../../rule/combat/triggered-action.md)'
```
