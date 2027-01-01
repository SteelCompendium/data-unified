---
action_type: '[Triggered Action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)'
class: beastheart
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: The target takes half the damage.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: You spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), and the target regains [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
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
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: The target takes half the damage.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: You spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), and the target regains [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
feature_type: ability
flavor: You siphon away the pain and endure it yourself.
keywords:
    - Magic
metadata:
    action_type: '[Triggered Action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)'
    class: beastheart
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
    effects:
        - effect: The target takes half the damage.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: You spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), and the target regains [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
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
usage: '[Triggered Action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)'
```
