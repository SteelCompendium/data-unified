---
agility: 1
companion: condor
file_basename: condor
file_dpath: monster/companion/beastheart/statblock
free_strike: 1 + M
intuition: 2
item_id: condor
item_name: Condor
keywords:
    - Animal
    - Companion
level: 1
might: 2
movement: Fly
name: Condor
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/condor
size: 1M
skills:
    - Alertness
source: mcdm.beastheart.v1
speed: 7
stability: 0
stamina: = yours
type: statblock
---

```ds-sb
agility: 1
ev: ""
features:
    - ability_type: Signature Ability
      distance: Melee 1
      effects:
        - effect: The target takes damage equal to 3 + the condor's [Might](../../../../rule/character/might.md) score. Additionally, enemies are [weakened](../../../../condition/weakened.md) while [adjacent](../../../../rule/combat/adjacent.md) to the condor until the end of your next [turn](../../../../rule/combat/turn.md).
          name: Effect
        - cost: Spend 1 Ferocity
          effect: An enemy who would be [weakened](../../../../condition/weakened.md) by this ability is [taunted](../../../../condition/taunted.md) instead.
      feature_type: ability
      flavor: I can't draw a bead on them with that infernal bird flapping in my face!
      keywords:
        - Companion
        - Melee
        - Weapon
      metadata:
        scc:
            - mcdm.beastheart.v1/feature.ability.companion.beastheart.condor.level-1/flurry-of-wings
      name: Flurry of Wings
      target: One creature or object
      type: feature
      usage: Maneuver
    - effects:
        - effect: While the condor is [flying](../../../../movement/fly.md) and has a [speed](../../../../rule/character/speed.md) greater than 0, [ranged](../../../../rule/combat/ranged.md) [strikes](../../../../rule/combat/strike.md) against them take a [bane](../../../../rule/dice/bane.md).
      feature_type: feature
      metadata:
        scc:
            - mcdm.beastheart.v1/feature.companion.beastheart.condor.level-1/moving-target
      name: Moving Target
      type: feature
free_strike: 1 + M
intuition: 2
keywords:
    - Animal
    - Companion
level: 1
metadata:
    scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/condor
    source: mcdm.beastheart.v1
might: 2
movement: Fly
name: Condor
organization: Companion
presence: 1
reason: -1
role: ""
size: 1M
skills:
    - Alertness
speed: 7
stability: 0
stamina: = yours
type: statblock
```
