---
agility: 2
companion: spider
file_basename: spider
file_dpath: monster/companion/beastheart/statblock
free_strike: 1 + M
intuition: 2
item_id: spider
item_name: Spider
keywords:
    - Animal
    - Companion
level: 1
might: 2
movement: Climb
name: Spider
organization: Companion
presence: 1
reason: -1
scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/spider
size: 1M
skills:
    - Sneak
source: mcdm.beastheart.v1
speed: 5
stability: 1
stamina: = yours
type: statblock
---

```ds-sb
agility: 2
ev: ""
features:
    - ability_type: Signature Ability
      distance: Ranged 5
      effects:
        - effect: If the target has M < AVERAGE, they are [restrained](../../../../condition/restrained.md) until the end of their next [turn](../../../../rule/combat/turn.md).
          name: Effect
        - cost: Spend 1 Ferocity
          effect: If the target has M < STRONG, they are [restrained](../../../../condition/restrained.md) (save ends).
      feature_type: ability
      flavor: The spider fires a ball of sticky silk.
      keywords:
        - Companion
        - Ranged
        - Weapon
      metadata:
        scc:
            - mcdm.beastheart.v1/feature.ability.companion.beastheart.spider.level-1/web-shot
      name: Web Shot
      target: One enemy
      type: feature
      usage: Maneuver
    - effects:
        - effect: Whenever the spider makes a [strike](../../../../rule/combat/strike.md) against a [restrained](../../../../condition/restrained.md) creature, the spider deals extra poison damage equal to twice their [Intuition](../../../../rule/character/intuition.md) score.
      feature_type: feature
      metadata:
        scc:
            - mcdm.beastheart.v1/feature.companion.beastheart.spider.level-1/come-into-my-parlor
      name: Come Into My Parlor
      type: feature
free_strike: 1 + M
intuition: 2
keywords:
    - Animal
    - Companion
level: 1
metadata:
    scc: mcdm.beastheart.v1/monster.companion.beastheart.statblock/spider
    source: mcdm.beastheart.v1
might: 2
movement: Climb
name: Spider
organization: Companion
presence: 1
reason: -1
role: ""
size: 1M
skills:
    - Sneak
speed: 5
stability: 1
stamina: = yours
type: statblock
```
