---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: If your companion is within range and can fit into the target space, they [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) to the space. They can then make a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike).
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) increases to [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 15.
feature_type: ability
file_basename: living-arrow
file_dpath: feature/ability/beastheart/level-1
flavor: You point, and your companion appears.
item_id: living-arrow
item_name: Living Arrow
keywords:
    - Beastheart
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
level: "1"
name: Living Arrow
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/living-arrow
source: mcdm.beastheart.v1
subclass: guardian
target: One unoccupied space
type: ability
---

```ds-feature
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: If your companion is within range and can fit into the target space, they [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) to the space. They can then make a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike).
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) increases to [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 15.
feature_type: ability
flavor: You point, and your companion appears.
keywords:
    - Beastheart
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
    effects:
        - effect: If your companion is within range and can fit into the target space, they [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) to the space. They can then make a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike).
          name: Effect
        - cost: Spend 1 Ferocity
          effect: The [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) increases to [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 15.
    flavor: You point, and your companion appears.
    keywords:
        - Beastheart
        - Magic
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    level: "1"
    name: Living Arrow
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/living-arrow
    subclass: guardian
    target: One unoccupied space
    type: ability
name: Living Arrow
target: One unoccupied space
type: feature
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
