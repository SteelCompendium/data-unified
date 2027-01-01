---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
cost_amount: "11"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 12 + M damage
      tier2: 18 + M damage
      tier3: 24 + M damage
    - effect: Up to three creatures within 2 squares of the target gain [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to half the damage dealt.
      name: Effect
feature_type: ability
file_basename: life-drinking-wound
file_dpath: feature/ability/beastheart/level-8
flavor: As your attack strikes home, your enemy's escaping life force drifts to your allies in crimson threads.
item_id: life-drinking-wound
item_name: Life-Drinking Wound
keywords:
    - Beastheart
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "8"
name: Life-Drinking Wound
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-8/life-drinking-wound
source: mcdm.beastheart.v1
target: One creature
tier1: 12 + M damage
tier2: 18 + M damage
tier3: 24 + M damage
type: ability
---

```ds-feature
cost: 11 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 12 + M damage
      tier2: 18 + M damage
      tier3: 24 + M damage
    - effect: Up to three creatures within 2 squares of the target gain [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to half the damage dealt.
      name: Effect
feature_type: ability
flavor: As your attack strikes home, your enemy's escaping life force drifts to your allies in crimson threads.
keywords:
    - Beastheart
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 11 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 12 + M damage
          tier2: 18 + M damage
          tier3: 24 + M damage
        - effect: Up to three creatures within 2 squares of the target gain [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to half the damage dealt.
          name: Effect
    flavor: As your attack strikes home, your enemy's escaping life force drifts to your allies in crimson threads.
    keywords:
        - Beastheart
        - Magic
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "8"
    name: Life-Drinking Wound
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-8/life-drinking-wound
    target: One creature
    tier1: 12 + M damage
    tier2: 18 + M damage
    tier3: 24 + M damage
    type: ability
name: Life-Drinking Wound
target: One creature
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
