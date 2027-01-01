---
action_type: '[Maneuver](../../../../rule/combat/turn.md)'
class: beastheart
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - effect: The target takes damage equal to 3 + your [Might](../../../../rule/character/might.md) score, and if they have M < AVERAGE, they are knocked [prone](../../../../condition/prone.md).
      name: Effect
    - effect: You can move up to 3 squares before and after you use this ability. During this movement, a [prone](../../../../condition/prone.md) enemy's space doesn't count as [difficult terrain](../../../../movement/difficult-terrain.md), and the first time you enter a [prone](../../../../condition/prone.md) enemy's space, that enemy takes cold damage equal to your [Might](../../../../rule/character/might.md) score.
    - cost: Spend 1 Ferocity
      effect: If the target has M < STRONG, they are knocked [prone](../../../../condition/prone.md).
feature_type: ability
file_basename: avalanche-rush
file_dpath: feature/ability/beastheart/level-1
flavor: You ride a cascade of ice over your foes.
item_id: avalanche-rush
item_name: Avalanche Rush
keywords:
    - Beastheart
    - '[Melee](../../../../rule/combat/melee.md)'
    - Weapon
level: "1"
name: Avalanche Rush
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/avalanche-rush
source: mcdm.beastheart.v1
subclass: punisher
target: One creature
type: ability
---

```ds-feature
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - effect: The target takes damage equal to 3 + your [Might](../../../../rule/character/might.md) score, and if they have M < AVERAGE, they are knocked [prone](../../../../condition/prone.md).
      name: Effect
    - effect: You can move up to 3 squares before and after you use this ability. During this movement, a [prone](../../../../condition/prone.md) enemy's space doesn't count as [difficult terrain](../../../../movement/difficult-terrain.md), and the first time you enter a [prone](../../../../condition/prone.md) enemy's space, that enemy takes cold damage equal to your [Might](../../../../rule/character/might.md) score.
    - cost: Spend 1 Ferocity
      effect: If the target has M < STRONG, they are knocked [prone](../../../../condition/prone.md).
feature_type: ability
flavor: You ride a cascade of ice over your foes.
keywords:
    - Beastheart
    - '[Melee](../../../../rule/combat/melee.md)'
    - Weapon
metadata:
    action_type: '[Maneuver](../../../../rule/combat/turn.md)'
    class: beastheart
    distance: '[Melee](../../../../rule/combat/melee.md) 1'
    effects:
        - effect: The target takes damage equal to 3 + your [Might](../../../../rule/character/might.md) score, and if they have M < AVERAGE, they are knocked [prone](../../../../condition/prone.md).
          name: Effect
        - effect: You can move up to 3 squares before and after you use this ability. During this movement, a [prone](../../../../condition/prone.md) enemy's space doesn't count as [difficult terrain](../../../../movement/difficult-terrain.md), and the first time you enter a [prone](../../../../condition/prone.md) enemy's space, that enemy takes cold damage equal to your [Might](../../../../rule/character/might.md) score.
        - cost: Spend 1 Ferocity
          effect: If the target has M < STRONG, they are knocked [prone](../../../../condition/prone.md).
    flavor: You ride a cascade of ice over your foes.
    keywords:
        - Beastheart
        - '[Melee](../../../../rule/combat/melee.md)'
        - Weapon
    level: "1"
    name: Avalanche Rush
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/avalanche-rush
    subclass: punisher
    target: One creature
    type: ability
name: Avalanche Rush
target: One creature
type: feature
usage: '[Maneuver](../../../../rule/combat/turn.md)'
```
