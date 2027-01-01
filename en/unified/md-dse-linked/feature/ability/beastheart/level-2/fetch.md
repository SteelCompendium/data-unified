---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 5 Ferocity
cost_amount: "5"
cost_resource: Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - effect: Your companion can [teleport](../../../../movement/teleport.md) up to 5 squares before and after making the [power roll](../../../../rule/dice/power-roll.md). Instead of grabbing the target, your companion can pick up a target object that is smaller than they are. You can forgo dealing damage with this ability.
      name: Effect
      roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 6 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
      tier2: 8 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
      tier3: 12 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
    - effect: After making the [power roll](../../../../rule/dice/power-roll.md), your companion can [teleport](../../../../movement/teleport.md) with a [grabbed](../../../../condition/grabbed.md) creature or held object, provided the creature or object can fit in the destination. You choose which squares [adjacent](../../../../rule/combat/adjacent.md) to your companion the [grabbed](../../../../condition/grabbed.md) creature or held object is [teleported](../../../../movement/teleport.md) to.
feature_type: ability
file_basename: fetch
file_dpath: feature/ability/beastheart/level-2
flavor: Your companion blinks out of existence, returning with a visitor you were particularly hoping to meet.
item_id: fetch
item_name: Fetch!
keywords:
    - Companion
    - Magic
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
level: "2"
name: Fetch!
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/fetch
source: mcdm.beastheart.v1
subclass: guardian
target: One creature or object
tier1: 6 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
tier2: 8 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
tier3: 12 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
type: ability
---

```ds-feature
cost: 5 Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - effect: Your companion can [teleport](../../../../movement/teleport.md) up to 5 squares before and after making the [power roll](../../../../rule/dice/power-roll.md). Instead of grabbing the target, your companion can pick up a target object that is smaller than they are. You can forgo dealing damage with this ability.
      name: Effect
      roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 6 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
      tier2: 8 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
      tier3: 12 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
    - effect: After making the [power roll](../../../../rule/dice/power-roll.md), your companion can [teleport](../../../../movement/teleport.md) with a [grabbed](../../../../condition/grabbed.md) creature or held object, provided the creature or object can fit in the destination. You choose which squares [adjacent](../../../../rule/combat/adjacent.md) to your companion the [grabbed](../../../../condition/grabbed.md) creature or held object is [teleported](../../../../movement/teleport.md) to.
feature_type: ability
flavor: Your companion blinks out of existence, returning with a visitor you were particularly hoping to meet.
keywords:
    - Companion
    - Magic
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
metadata:
    action_type: '[Main action](../../../../rule/combat/turn.md)'
    class: beastheart
    cost: 5 Ferocity
    distance: '[Melee](../../../../rule/combat/melee.md) 1'
    effects:
        - effect: Your companion can [teleport](../../../../movement/teleport.md) up to 5 squares before and after making the [power roll](../../../../rule/dice/power-roll.md). Instead of grabbing the target, your companion can pick up a target object that is smaller than they are. You can forgo dealing damage with this ability.
          name: Effect
          roll: Power Roll + [Might](../../../../rule/character/might.md)
          tier1: 6 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
          tier2: 8 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
          tier3: 12 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
        - effect: After making the [power roll](../../../../rule/dice/power-roll.md), your companion can [teleport](../../../../movement/teleport.md) with a [grabbed](../../../../condition/grabbed.md) creature or held object, provided the creature or object can fit in the destination. You choose which squares [adjacent](../../../../rule/combat/adjacent.md) to your companion the [grabbed](../../../../condition/grabbed.md) creature or held object is [teleported](../../../../movement/teleport.md) to.
    flavor: Your companion blinks out of existence, returning with a visitor you were particularly hoping to meet.
    keywords:
        - Companion
        - Magic
        - '[Melee](../../../../rule/combat/melee.md)'
        - '[Strike](../../../../rule/combat/strike.md)'
        - Weapon
    level: "2"
    name: Fetch!
    power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/fetch
    subclass: guardian
    target: One creature or object
    tier1: 6 + M damage; M < WEAK [grabbed](../../../../condition/grabbed.md)
    tier2: 8 + M damage; M < AVERAGE [grabbed](../../../../condition/grabbed.md)
    tier3: 12 + M damage; M < STRONG [grabbed](../../../../condition/grabbed.md)
    type: ability
name: Fetch!
target: One creature or object
type: feature
usage: '[Main action](../../../../rule/combat/turn.md)'
```
