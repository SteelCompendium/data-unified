---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
cost_amount: "5"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 3 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier2: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier3: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    - effect: If the target is [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) at least 1 square, an enemy [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the target at the end of this [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) is also targeted by this ability's [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), but they don't trigger this effect.
      name: Effect
feature_type: ability
file_basename: foe-bowling
file_dpath: feature/ability/beastheart/level-2
flavor: Your companion sends one enemy tumbling into another, taking them both out.
item_id: foe-bowling
item_name: Foe Bowling
keywords:
    - Charge
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "2"
name: Foe Bowling
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/foe-bowling
source: mcdm.beastheart.v1
subclass: punisher
target: One creature
tier1: 3 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier2: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier3: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)
type: ability
---

```ds-feature
cost: 5 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 3 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier2: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier3: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    - effect: If the target is [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) at least 1 square, an enemy [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the target at the end of this [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) is also targeted by this ability's [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), but they don't trigger this effect.
      name: Effect
feature_type: ability
flavor: Your companion sends one enemy tumbling into another, taking them both out.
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
          tier1: 3 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier2: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier3: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)
        - effect: If the target is [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) at least 1 square, an enemy [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the target at the end of this [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement) is also targeted by this ability's [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), but they don't trigger this effect.
          name: Effect
    flavor: Your companion sends one enemy tumbling into another, taking them both out.
    keywords:
        - Charge
        - Companion
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "2"
    name: Foe Bowling
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/foe-bowling
    subclass: punisher
    target: One creature
    tier1: 3 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    tier2: 5 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3; M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    tier3: 8 + M damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    type: ability
name: Foe Bowling
target: One creature
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
