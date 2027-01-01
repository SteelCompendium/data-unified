---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 9 Ferocity
cost_amount: "9"
cost_resource: Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 10 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
      tier2: 15 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
      tier3: 20 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
    - effect: Each ally [adjacent](../../../../rule/combat/adjacent.md) to the target can use a free [triggered action](../../../../rule/combat/triggered-action.md) to deal damage to the target equal to their highest [characteristic](../../../../rule/character/characteristic.md) score.
      name: Effect
feature_type: ability
file_basename: dogpile
file_dpath: feature/ability/beastheart/level-5
flavor: You and your allies surround your enemy like a pack of wolves, mobbing them and pulling them down.
item_id: dogpile
item_name: Dogpile
keywords:
    - Beastheart
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
level: "5"
name: Dogpile
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-5/dogpile
source: mcdm.beastheart.v1
target: One creature
tier1: 10 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
tier2: 15 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
tier3: 20 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
type: ability
---

```ds-feature
cost: 9 Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 10 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
      tier2: 15 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
      tier3: 20 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
    - effect: Each ally [adjacent](../../../../rule/combat/adjacent.md) to the target can use a free [triggered action](../../../../rule/combat/triggered-action.md) to deal damage to the target equal to their highest [characteristic](../../../../rule/character/characteristic.md) score.
      name: Effect
feature_type: ability
flavor: You and your allies surround your enemy like a pack of wolves, mobbing them and pulling them down.
keywords:
    - Beastheart
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
metadata:
    action_type: '[Main action](../../../../rule/combat/turn.md)'
    class: beastheart
    cost: 9 Ferocity
    distance: '[Melee](../../../../rule/combat/melee.md) 1'
    effects:
        - roll: Power Roll + [Might](../../../../rule/character/might.md)
          tier1: 10 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
          tier2: 15 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
          tier3: 20 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
        - effect: Each ally [adjacent](../../../../rule/combat/adjacent.md) to the target can use a free [triggered action](../../../../rule/combat/triggered-action.md) to deal damage to the target equal to their highest [characteristic](../../../../rule/character/characteristic.md) score.
          name: Effect
    flavor: You and your allies surround your enemy like a pack of wolves, mobbing them and pulling them down.
    keywords:
        - Beastheart
        - '[Melee](../../../../rule/combat/melee.md)'
        - '[Strike](../../../../rule/combat/strike.md)'
        - Weapon
    level: "5"
    name: Dogpile
    power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-5/dogpile
    target: One creature
    tier1: 10 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
    tier2: 15 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
    tier3: 20 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md) and [prone](../../../../condition/prone.md)
    type: ability
name: Dogpile
target: One creature
type: feature
usage: '[Main action](../../../../rule/combat/turn.md)'
```
