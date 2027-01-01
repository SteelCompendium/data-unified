---
action_type: '[Triggered Action](../../../../rule/combat/triggered-action.md)'
class: beastheart
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - effect: The target takes half the damage.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: You spend a [Recovery](../../../../rule/health/recoveries.md) without regaining [Stamina](../../../../rule/health/stamina.md), and the target regains [Stamina](../../../../rule/health/stamina.md) equal to your [recovery value](../../../../rule/health/recoveries.md).
feature_type: ability
file_basename: the-pack-defends
file_dpath: feature/ability/beastheart/level-1
flavor: You siphon away the pain and endure it yourself.
item_id: the-pack-defends
item_name: The Pack Defends
keywords:
    - Magic
level: "1"
name: The Pack Defends
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/the-pack-defends
source: mcdm.beastheart.v1
subclass: guardian
target: One ally
trigger: The target takes damage.
type: ability
---

```ds-feature
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - effect: The target takes half the damage.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: You spend a [Recovery](../../../../rule/health/recoveries.md) without regaining [Stamina](../../../../rule/health/stamina.md), and the target regains [Stamina](../../../../rule/health/stamina.md) equal to your [recovery value](../../../../rule/health/recoveries.md).
feature_type: ability
flavor: You siphon away the pain and endure it yourself.
keywords:
    - Magic
metadata:
    action_type: '[Triggered Action](../../../../rule/combat/triggered-action.md)'
    class: beastheart
    distance: '[Melee](../../../../rule/combat/melee.md) 1'
    effects:
        - effect: The target takes half the damage.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: You spend a [Recovery](../../../../rule/health/recoveries.md) without regaining [Stamina](../../../../rule/health/stamina.md), and the target regains [Stamina](../../../../rule/health/stamina.md) equal to your [recovery value](../../../../rule/health/recoveries.md).
    flavor: You siphon away the pain and endure it yourself.
    keywords:
        - Magic
    level: "1"
    name: The Pack Defends
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/the-pack-defends
    subclass: guardian
    target: One ally
    trigger: The target takes damage.
    type: ability
name: The Pack Defends
target: One ally
trigger: The target takes damage.
type: feature
usage: '[Triggered Action](../../../../rule/combat/triggered-action.md)'
```
