---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 3 Ferocity
cost_amount: "3"
cost_resource: Ferocity
distance: 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier2: 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier3: 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    - cost: Spend 1 Ferocity
      effect: This ability also affects a 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
feature_type: ability
file_basename: bring-the-thunder
file_dpath: feature/ability/beastheart/level-1
flavor: Your companion unleashes a shattering roar, screech, or howl that terrifies your foes—or at least gets their attention.
item_id: bring-the-thunder
item_name: Bring the Thunder
keywords:
    - Area
    - Companion
    - Magic
level: "1"
name: Bring the Thunder
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/bring-the-thunder
source: mcdm.beastheart.v1
target: Each enemy in the area
tier1: 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
tier2: 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
tier3: 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
type: ability
---

```ds-feature
cost: 3 Ferocity
distance: 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier2: 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier3: 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    - cost: Spend 1 Ferocity
      effect: This ability also affects a 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
feature_type: ability
flavor: Your companion unleashes a shattering roar, screech, or howl that terrifies your foes—or at least gets their attention.
keywords:
    - Area
    - Companion
    - Magic
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 3 Ferocity
    distance: 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
    effects:
        - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
          tier1: 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
          tier2: 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
          tier3: 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
        - cost: Spend 1 Ferocity
          effect: This ability also affects a 2 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
    flavor: Your companion unleashes a shattering roar, screech, or howl that terrifies your foes—or at least gets their attention.
    keywords:
        - Area
        - Companion
        - Magic
    level: "1"
    name: Bring the Thunder
    power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/bring-the-thunder
    target: Each enemy in the area
    tier1: 3 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
    tier2: 5 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
    tier3: 7 sonic damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    type: ability
name: Bring the Thunder
target: Each enemy in the area
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
