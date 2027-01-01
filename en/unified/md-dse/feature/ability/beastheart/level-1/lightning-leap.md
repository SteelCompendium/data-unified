---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: The target takes damage equal to 3 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. Before you use this ability, you can [jump](scc.v1:mcdm.heroes.v1/movement/jump) up to a number of squares equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score in a straight line. During this jump, enemies' spaces don't count as [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain) for you. The target takes extra lightning damage equal to the number of squares you jumped this way.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: Your jump doesn't provoke [opportunity attacks](scc.v1:mcdm.heroes.v1/rule.combat/opportunity-attack).
feature_type: ability
file_basename: lightning-leap
file_dpath: feature/ability/beastheart/level-1
flavor: You summon a lightning bolt and ride it into battle.
item_id: lightning-leap
item_name: Lightning Leap
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - Weapon
level: "1"
name: Lightning Leap
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/lightning-leap
source: mcdm.beastheart.v1
subclass: prowler
target: One creature
type: ability
---

```ds-feature
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: The target takes damage equal to 3 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. Before you use this ability, you can [jump](scc.v1:mcdm.heroes.v1/movement/jump) up to a number of squares equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score in a straight line. During this jump, enemies' spaces don't count as [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain) for you. The target takes extra lightning damage equal to the number of squares you jumped this way.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: Your jump doesn't provoke [opportunity attacks](scc.v1:mcdm.heroes.v1/rule.combat/opportunity-attack).
feature_type: ability
flavor: You summon a lightning bolt and ride it into battle.
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - Weapon
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
    effects:
        - effect: The target takes damage equal to 3 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. Before you use this ability, you can [jump](scc.v1:mcdm.heroes.v1/movement/jump) up to a number of squares equal to your [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score in a straight line. During this jump, enemies' spaces don't count as [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain) for you. The target takes extra lightning damage equal to the number of squares you jumped this way.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: Your jump doesn't provoke [opportunity attacks](scc.v1:mcdm.heroes.v1/rule.combat/opportunity-attack).
    flavor: You summon a lightning bolt and ride it into battle.
    keywords:
        - Beastheart
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - Weapon
    level: "1"
    name: Lightning Leap
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/lightning-leap
    subclass: prowler
    target: One creature
    type: ability
name: Lightning Leap
target: One creature
type: feature
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
