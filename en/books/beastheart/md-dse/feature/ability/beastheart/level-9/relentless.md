---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
cost_amount: "11"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 11 + M damage; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier2: 17 + M damage; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier3: 22 + M damage; P < STRONG [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
    - effect: While the target is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) this way, all creatures except your companion have immunity 10 to damage dealt by the target.
      name: Effect
feature_type: ability
file_basename: relentless
file_dpath: feature/ability/beastheart/level-9
flavor: Your companion launches at your foe, shielding allies with their body.
item_id: relentless
item_name: Relentless
keywords:
    - Charge
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "9"
name: Relentless
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/relentless
source: mcdm.beastheart.v1
subclass: guardian
target: One enemy
tier1: 11 + M damage; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
tier2: 17 + M damage; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
tier3: 22 + M damage; P < STRONG [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
type: ability
---

```ds-feature
cost: 11 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 11 + M damage; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier2: 17 + M damage; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
      tier3: 22 + M damage; P < STRONG [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
    - effect: While the target is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) this way, all creatures except your companion have immunity 10 to damage dealt by the target.
      name: Effect
feature_type: ability
flavor: Your companion launches at your foe, shielding allies with their body.
keywords:
    - Charge
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 11 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 11 + M damage; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
          tier2: 17 + M damage; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
          tier3: 22 + M damage; P < STRONG [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
        - effect: While the target is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) this way, all creatures except your companion have immunity 10 to damage dealt by the target.
          name: Effect
    flavor: Your companion launches at your foe, shielding allies with their body.
    keywords:
        - Charge
        - Companion
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "9"
    name: Relentless
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/relentless
    subclass: guardian
    target: One enemy
    tier1: 11 + M damage; P < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
    tier2: 17 + M damage; P < AVERAGE [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
    tier3: 22 + M damage; P < STRONG [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends)
    type: ability
name: Relentless
target: One enemy
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
