---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 5 Ferocity
cost_amount: "5"
cost_resource: Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 8 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
      tier2: 12 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
      tier3: 16 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
    - effect: If you grab the target while your companion is [adjacent](../../../../rule/combat/adjacent.md) to them, your companion can make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against the target.
      name: Effect
feature_type: ability
file_basename: you-let-me-get-too-close
file_dpath: feature/ability/beastheart/level-1
flavor: The wilderness has no concept of fair play.
item_id: you-let-me-get-too-close
item_name: You Let Me Get Too Close
keywords:
    - Beastheart
    - Charge
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
level: "1"
name: You Let Me Get Too Close
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/you-let-me-get-too-close
source: mcdm.beastheart.v1
target: One creature
tier1: 8 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
tier2: 12 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
tier3: 16 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
type: ability
---

```ds-feature
cost: 5 Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 8 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
      tier2: 12 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
      tier3: 16 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
    - effect: If you grab the target while your companion is [adjacent](../../../../rule/combat/adjacent.md) to them, your companion can make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against the target.
      name: Effect
feature_type: ability
flavor: The wilderness has no concept of fair play.
keywords:
    - Beastheart
    - Charge
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
metadata:
    action_type: '[Main action](../../../../rule/combat/turn.md)'
    class: beastheart
    cost: 5 Ferocity
    distance: '[Melee](../../../../rule/combat/melee.md) 1'
    effects:
        - roll: Power Roll + [Might](../../../../rule/character/might.md)
          tier1: 8 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
          tier2: 12 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
          tier3: 16 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
        - effect: If you grab the target while your companion is [adjacent](../../../../rule/combat/adjacent.md) to them, your companion can make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against the target.
          name: Effect
    flavor: The wilderness has no concept of fair play.
    keywords:
        - Beastheart
        - Charge
        - '[Melee](../../../../rule/combat/melee.md)'
        - '[Strike](../../../../rule/combat/strike.md)'
        - Weapon
    level: "1"
    name: You Let Me Get Too Close
    power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/you-let-me-get-too-close
    target: One creature
    tier1: 8 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
    tier2: 12 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
    tier3: 16 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
    type: ability
name: You Let Me Get Too Close
target: One creature
type: feature
usage: '[Main action](../../../../rule/combat/turn.md)'
```
