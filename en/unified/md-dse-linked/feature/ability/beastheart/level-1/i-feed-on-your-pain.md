---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 5 Ferocity
cost_amount: "5"
cost_resource: Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1 or [ranged](../../../../rule/combat/ranged.md) 5'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 8 + M damage
      tier2: 12 + M damage
      tier3: 16 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)
    - effect: If the target is killed by this damage, or is [winded](../../../../rule/health/winded.md) or [bleeding](../../../../condition/bleeding.md) after taking this damage, you gain 2 [surges](../../../../rule/resource/surge.md).
      name: Effect
feature_type: ability
file_basename: i-feed-on-your-pain
file_dpath: feature/ability/beastheart/level-1
flavor: Invigorated by the smell of blood, you strike a savage blow.
item_id: i-feed-on-your-pain
item_name: I Feed On Your Pain!
keywords:
    - Beastheart
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Ranged](../../../../rule/combat/ranged.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
level: "1"
name: I Feed On Your Pain!
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/i-feed-on-your-pain
source: mcdm.beastheart.v1
target: One creature
tier1: 8 + M damage
tier2: 12 + M damage
tier3: 16 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)
type: ability
---

```ds-feature
cost: 5 Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1 or [ranged](../../../../rule/combat/ranged.md) 5'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 8 + M damage
      tier2: 12 + M damage
      tier3: 16 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)
    - effect: If the target is killed by this damage, or is [winded](../../../../rule/health/winded.md) or [bleeding](../../../../condition/bleeding.md) after taking this damage, you gain 2 [surges](../../../../rule/resource/surge.md).
      name: Effect
feature_type: ability
flavor: Invigorated by the smell of blood, you strike a savage blow.
keywords:
    - Beastheart
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Ranged](../../../../rule/combat/ranged.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
metadata:
    action_type: '[Main action](../../../../rule/combat/turn.md)'
    class: beastheart
    cost: 5 Ferocity
    distance: '[Melee](../../../../rule/combat/melee.md) 1 or [ranged](../../../../rule/combat/ranged.md) 5'
    effects:
        - roll: Power Roll + [Might](../../../../rule/character/might.md)
          tier1: 8 + M damage
          tier2: 12 + M damage
          tier3: 16 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)
        - effect: If the target is killed by this damage, or is [winded](../../../../rule/health/winded.md) or [bleeding](../../../../condition/bleeding.md) after taking this damage, you gain 2 [surges](../../../../rule/resource/surge.md).
          name: Effect
    flavor: Invigorated by the smell of blood, you strike a savage blow.
    keywords:
        - Beastheart
        - '[Melee](../../../../rule/combat/melee.md)'
        - '[Ranged](../../../../rule/combat/ranged.md)'
        - '[Strike](../../../../rule/combat/strike.md)'
        - Weapon
    level: "1"
    name: I Feed On Your Pain!
    power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/i-feed-on-your-pain
    target: One creature
    tier1: 8 + M damage
    tier2: 12 + M damage
    tier3: 16 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)
    type: ability
name: I Feed On Your Pain!
target: One creature
type: feature
usage: '[Main action](../../../../rule/combat/turn.md)'
```
