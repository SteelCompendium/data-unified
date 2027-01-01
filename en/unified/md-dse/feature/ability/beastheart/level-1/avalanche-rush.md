---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: The target takes damage equal to 3 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and if they have M < AVERAGE, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
      name: Effect
    - effect: You can move up to 3 squares before and after you use this ability. During this movement, a [prone](scc.v1:mcdm.heroes.v1/condition/prone) enemy's space doesn't count as [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain), and the first time you enter a [prone](scc.v1:mcdm.heroes.v1/condition/prone) enemy's space, that enemy takes cold damage equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
    - cost: Spend 1 Ferocity
      effect: If the target has M < STRONG, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
feature_type: ability
file_basename: avalanche-rush
file_dpath: feature/ability/beastheart/level-1
flavor: You ride a cascade of ice over your foes.
item_id: avalanche-rush
item_name: Avalanche Rush
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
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
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: The target takes damage equal to 3 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and if they have M < AVERAGE, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
      name: Effect
    - effect: You can move up to 3 squares before and after you use this ability. During this movement, a [prone](scc.v1:mcdm.heroes.v1/condition/prone) enemy's space doesn't count as [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain), and the first time you enter a [prone](scc.v1:mcdm.heroes.v1/condition/prone) enemy's space, that enemy takes cold damage equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
    - cost: Spend 1 Ferocity
      effect: If the target has M < STRONG, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
feature_type: ability
flavor: You ride a cascade of ice over your foes.
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - Weapon
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
    effects:
        - effect: The target takes damage equal to 3 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and if they have M < AVERAGE, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
          name: Effect
        - effect: You can move up to 3 squares before and after you use this ability. During this movement, a [prone](scc.v1:mcdm.heroes.v1/condition/prone) enemy's space doesn't count as [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain), and the first time you enter a [prone](scc.v1:mcdm.heroes.v1/condition/prone) enemy's space, that enemy takes cold damage equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
        - cost: Spend 1 Ferocity
          effect: If the target has M < STRONG, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
    flavor: You ride a cascade of ice over your foes.
    keywords:
        - Beastheart
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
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
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
