---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
cost_amount: "11"
cost_resource: Ferocity
distance: 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier2: 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier3: 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    - effect: While [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) this way, a creature takes 10 psychic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
      name: Effect
    - cost: Spend 1 Ferocity
      effect: This ability also affects a 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
feature_type: ability
file_basename: banshee-howl
file_dpath: feature/ability/beastheart/level-9
flavor: Your companion's howl, screech, roar, or psychic emanation presages death to those who hear it.
item_id: banshee-howl
item_name: Banshee Howl
keywords:
    - Area
    - Companion
    - Magic
level: "9"
name: Banshee Howl
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/banshee-howl
source: mcdm.beastheart.v1
subclass: guardian
target: Each enemy in the area
tier1: 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier2: 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier3: 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
type: ability
---

```ds-feature
cost: 11 Ferocity
distance: 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier2: 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier3: 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    - effect: While [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) this way, a creature takes 10 psychic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
      name: Effect
    - cost: Spend 1 Ferocity
      effect: This ability also affects a 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
feature_type: ability
flavor: Your companion's howl, screech, roar, or psychic emanation presages death to those who hear it.
keywords:
    - Area
    - Companion
    - Magic
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 11 Ferocity
    distance: 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
    effects:
        - roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
          tier1: 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
          tier2: 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
          tier3: 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
        - effect: While [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) this way, a creature takes 10 psychic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
          name: Effect
        - cost: Spend 1 Ferocity
          effect: This ability also affects a 3 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst) originating from you. An enemy in both areas is only affected once.
    flavor: Your companion's howl, screech, roar, or psychic emanation presages death to those who hear it.
    keywords:
        - Area
        - Companion
        - Magic
    level: "9"
    name: Banshee Howl
    power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/banshee-howl
    subclass: guardian
    target: Each enemy in the area
    tier1: 5 sonic damage; I < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    tier2: 10 sonic damage; I < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    tier3: 15 sonic damage; I < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    type: ability
name: Banshee Howl
target: Each enemy in the area
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
