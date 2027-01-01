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
        - effect: The target takes damage equal to 3 + the condor's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. Additionally, enemies are [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) while [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the condor until the end of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
          name: Effect
        - cost: Spend 1 Ferocity
          effect: An enemy who would be [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) by this ability is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) instead.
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
        - effect: While the condor is [flying](scc.v1:mcdm.heroes.v1/movement/fly) and has a [speed](scc.v1:mcdm.heroes.v1/rule.character/speed) greater than 0, [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against them take a [bane](scc.v1:mcdm.heroes.v1/rule.dice/bane).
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
