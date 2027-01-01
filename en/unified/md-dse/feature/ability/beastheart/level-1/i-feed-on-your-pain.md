---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
cost_amount: "5"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 8 + M damage
      tier2: 12 + M damage
      tier3: 16 + M damage; M < STRONG [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) (save ends)
    - effect: If the target is killed by this damage, or is [winded](scc.v1:mcdm.heroes.v1/rule.health/winded) or [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) after taking this damage, you gain 2 [surges](scc.v1:mcdm.heroes.v1/rule.resource/surge).
      name: Effect
feature_type: ability
file_basename: i-feed-on-your-pain
file_dpath: feature/ability/beastheart/level-1
flavor: Invigorated by the smell of blood, you strike a savage blow.
item_id: i-feed-on-your-pain
item_name: I Feed On Your Pain!
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "1"
name: I Feed On Your Pain!
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/i-feed-on-your-pain
source: mcdm.beastheart.v1
target: One creature
tier1: 8 + M damage
tier2: 12 + M damage
tier3: 16 + M damage; M < STRONG [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) (save ends)
type: ability
---

```ds-feature
cost: 5 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 8 + M damage
      tier2: 12 + M damage
      tier3: 16 + M damage; M < STRONG [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) (save ends)
    - effect: If the target is killed by this damage, or is [winded](scc.v1:mcdm.heroes.v1/rule.health/winded) or [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) after taking this damage, you gain 2 [surges](scc.v1:mcdm.heroes.v1/rule.resource/surge).
      name: Effect
feature_type: ability
flavor: Invigorated by the smell of blood, you strike a savage blow.
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 5 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 8 + M damage
          tier2: 12 + M damage
          tier3: 16 + M damage; M < STRONG [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) (save ends)
        - effect: If the target is killed by this damage, or is [winded](scc.v1:mcdm.heroes.v1/rule.health/winded) or [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) after taking this damage, you gain 2 [surges](scc.v1:mcdm.heroes.v1/rule.resource/surge).
          name: Effect
    flavor: Invigorated by the smell of blood, you strike a savage blow.
    keywords:
        - Beastheart
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "1"
    name: I Feed On Your Pain!
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/i-feed-on-your-pain
    target: One creature
    tier1: 8 + M damage
    tier2: 12 + M damage
    tier3: 16 + M damage; M < STRONG [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding) (save ends)
    type: ability
name: I Feed On Your Pain!
target: One creature
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
