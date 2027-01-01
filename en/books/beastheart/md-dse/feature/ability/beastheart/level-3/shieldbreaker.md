---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 7 Ferocity
cost_amount: "7"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 9 + M damage
      tier2: 14 + M damage
      tier3: 19 + M damage
    - effect: The next creature who damages the target before the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) gains 3 [surges](scc.v1:mcdm.heroes.v1/rule.resource/surge), which they can use on the triggering damage.
      name: Effect
feature_type: ability
file_basename: shieldbreaker
file_dpath: feature/ability/beastheart/level-3
flavor: You smash through their guard and shatter their armor, leaving them wide open.
item_id: shieldbreaker
item_name: Shieldbreaker
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "3"
name: Shieldbreaker
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-3/shieldbreaker
source: mcdm.beastheart.v1
target: One creature
tier1: 9 + M damage
tier2: 14 + M damage
tier3: 19 + M damage
type: ability
---

```ds-feature
cost: 7 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 9 + M damage
      tier2: 14 + M damage
      tier3: 19 + M damage
    - effect: The next creature who damages the target before the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) gains 3 [surges](scc.v1:mcdm.heroes.v1/rule.resource/surge), which they can use on the triggering damage.
      name: Effect
feature_type: ability
flavor: You smash through their guard and shatter their armor, leaving them wide open.
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 7 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 9 + M damage
          tier2: 14 + M damage
          tier3: 19 + M damage
        - effect: The next creature who damages the target before the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) gains 3 [surges](scc.v1:mcdm.heroes.v1/rule.resource/surge), which they can use on the triggering damage.
          name: Effect
    flavor: You smash through their guard and shatter their armor, leaving them wide open.
    keywords:
        - Beastheart
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "3"
    name: Shieldbreaker
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-3/shieldbreaker
    target: One creature
    tier1: 9 + M damage
    tier2: 14 + M damage
    tier3: 19 + M damage
    type: ability
name: Shieldbreaker
target: One creature
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
