---
action_type: '[Triggered Action](../../../../rule/combat/triggered-action.md)'
class: beastheart
distance: Self
effects:
    - effect: You take half the damage and [teleport](../../../../movement/teleport.md) up to 5 squares.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: When you [teleport](../../../../movement/teleport.md) this way, each enemy [adjacent](../../../../rule/combat/adjacent.md) to your original space takes lightning or fire damage (your choice) equal to your [Intuition](../../../../rule/character/intuition.md) score.
feature_type: ability
file_basename: pyre
file_dpath: feature/ability/beastheart/level-1
flavor: You burn to ash before your foes' eyes.
item_id: pyre
item_name: Pyre
keywords:
    - Magic
level: "1"
name: Pyre
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/pyre
source: mcdm.beastheart.v1
subclass: spark
target: Self
trigger: You take damage.
type: ability
---

```ds-feature
distance: Self
effects:
    - effect: You take half the damage and [teleport](../../../../movement/teleport.md) up to 5 squares.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: When you [teleport](../../../../movement/teleport.md) this way, each enemy [adjacent](../../../../rule/combat/adjacent.md) to your original space takes lightning or fire damage (your choice) equal to your [Intuition](../../../../rule/character/intuition.md) score.
feature_type: ability
flavor: You burn to ash before your foes' eyes.
keywords:
    - Magic
metadata:
    action_type: '[Triggered Action](../../../../rule/combat/triggered-action.md)'
    class: beastheart
    distance: Self
    effects:
        - effect: You take half the damage and [teleport](../../../../movement/teleport.md) up to 5 squares.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: When you [teleport](../../../../movement/teleport.md) this way, each enemy [adjacent](../../../../rule/combat/adjacent.md) to your original space takes lightning or fire damage (your choice) equal to your [Intuition](../../../../rule/character/intuition.md) score.
    flavor: You burn to ash before your foes' eyes.
    keywords:
        - Magic
    level: "1"
    name: Pyre
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/pyre
    subclass: spark
    target: Self
    trigger: You take damage.
    type: ability
name: Pyre
target: Self
trigger: You take damage.
type: feature
usage: '[Triggered Action](../../../../rule/combat/triggered-action.md)'
```
