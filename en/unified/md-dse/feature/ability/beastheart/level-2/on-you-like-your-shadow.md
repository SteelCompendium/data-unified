---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
cost_amount: "5"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage
      tier2: 8 + M damage
      tier3: 12 + M damage
    - effect: Your companion enters the target's space. Until your companion is no longer in the target's space, they can end their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in that space, [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against them also affect the target, and your [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against the target gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge).
      name: Effect
feature_type: ability
file_basename: on-you-like-your-shadow
file_dpath: feature/ability/beastheart/level-2
flavor: Your companion darts around their target, staying out of reach and using them as a shield.
item_id: on-you-like-your-shadow
item_name: On You Like Your Shadow
keywords:
    - Charge
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "2"
name: On You Like Your Shadow
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/on-you-like-your-shadow
source: mcdm.beastheart.v1
subclass: prowler
target: One creature or object
tier1: 5 + M damage
tier2: 8 + M damage
tier3: 12 + M damage
type: ability
---

```ds-feature
cost: 5 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage
      tier2: 8 + M damage
      tier3: 12 + M damage
    - effect: Your companion enters the target's space. Until your companion is no longer in the target's space, they can end their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in that space, [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against them also affect the target, and your [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against the target gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge).
      name: Effect
feature_type: ability
flavor: Your companion darts around their target, staying out of reach and using them as a shield.
keywords:
    - Charge
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 5 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 5 + M damage
          tier2: 8 + M damage
          tier3: 12 + M damage
        - effect: Your companion enters the target's space. Until your companion is no longer in the target's space, they can end their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in that space, [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against them also affect the target, and your [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against the target gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge).
          name: Effect
    flavor: Your companion darts around their target, staying out of reach and using them as a shield.
    keywords:
        - Charge
        - Companion
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "2"
    name: On You Like Your Shadow
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/on-you-like-your-shadow
    subclass: prowler
    target: One creature or object
    tier1: 5 + M damage
    tier2: 8 + M damage
    tier3: 12 + M damage
    type: ability
name: On You Like Your Shadow
target: One creature or object
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
