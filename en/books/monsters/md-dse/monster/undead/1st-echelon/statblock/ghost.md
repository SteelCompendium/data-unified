---
agility: 2
ev: "12"
file_basename: ghost
file_dpath: monster/undead/1st-echelon/statblock
free_strike: 4
immunities:
    - Corruption 3
    - poison 3
intuition: 0
item_id: ghost
item_name: Ghost
keywords:
    - Undead
level: 1
might: -2
movement: Fly, hover
name: Ghost
organization: Leader
presence: 3
reason: 0
scc: mcdm.monsters.v1/monster.undead.1st-echelon.statblock/ghost
size: 1M
source: mcdm.monsters.v1
speed: 6
stability: 1
stamina: "80"
type: statblock
---

```ds-sb
agility: 2
ev: "12"
features:
    - ability_type: Signature Ability
      distance: Ranged 5
      effects:
        - roll: Power Roll + 3
          tier1: 7 cold damage; P < 1 [slowed](scc.v1:mcdm.heroes.v1/condition/slowed) (save ends)
          tier2: 10 cold damage; P < 2 [slowed](scc.v1:mcdm.heroes.v1/condition/slowed) (save ends)
          tier3: 13 cold damage; P < 3 [slowed](scc.v1:mcdm.heroes.v1/condition/slowed) (save ends)
        - effect: The next strike made against the target gains an edge.
          name: Effect
      feature_type: ability
      icon: "\U0001F3F9"
      keywords:
        - Magic
        - Ranged
        - Strike
      name: Heat Death
      target: Two creatures
      type: feature
      usage: Main action
    - distance: Ranged 8
      effects:
        - effect: The target [shifts](scc.v1:mcdm.heroes.v1/movement/shifting) up to their speed.
          name: Effect
        - cost: 2 Malice
          effect: The ghost chooses one additional target.
      feature_type: ability
      icon: "\U0001F3F9"
      keywords:
        - Ranged
      name: Haunt
      target: Self or one ally with a Phasing trait
      type: feature
      usage: Maneuver
    - cost: 1 Malice
      distance: Melee 1
      effects:
        - effect: The ghost halves the damage from the strike and the target takes 2 sonic damage.
          name: Effect
      feature_type: ability
      icon: ❗️
      keywords:
        - Magic
        - Melee
      name: Shriek
      target: The triggering creature
      trigger: A creature within distance targets the ghost with a strike.
      type: feature
      usage: Triggered action
    - effects:
        - effect: Each undead with a Phasing trait within 10 squares of the ghost can't be made [slowed](scc.v1:mcdm.heroes.v1/condition/slowed) or [weakened](scc.v1:mcdm.heroes.v1/condition/weakened).
      feature_type: trait
      icon: ⭐️
      name: Phantom Flow
      type: feature
    - cost: Villain Action 1
      distance: 5 burst
      effects:
        - effect: Each target rises 1 square into the air and is vertically [pulled](scc.v1:mcdm.heroes.v1/movement/forced-movement) up to 5 squares toward the nearest enemy within 3 squares of the target.
          name: Effect
      feature_type: ability
      icon: ☠️
      keywords:
        - Area
        - Magic
      name: Paranormal Activity
      target: Each size 3 or smaller object in the area
      type: feature
      usage: '-'
    - cost: Villain Action 2
      distance: 5 burst
      effects:
        - roll: Power Roll + 3
          tier1: P < 1 the target is levitated (EoT)
          tier2: P < 2 the target is levitated (EoT)
          tier3: P < 3 the target is levitated until the end of the encounter
        - effect: A levitated target floats 1 square off the ground when first affected, then rises 1 square at the end of each of their turns. If a levitated target can't already [fly](scc.v1:mcdm.heroes.v1/movement/fly), they can [fly](scc.v1:mcdm.heroes.v1/movement/fly) horizontally (not vertically) but are [slowed](scc.v1:mcdm.heroes.v1/condition/slowed) and [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) while flying this way.
          name: Effect
      feature_type: ability
      icon: ☠️
      keywords:
        - Area
        - Magic
      name: Spirited Away
      target: Each enemy in the area
      type: feature
      usage: '-'
    - cost: Villain Action 3
      distance: 5 burst
      effects:
        - roll: Power Roll + 3
          tier1: 3 sonic damage
          tier2: 5 sonic damage
          tier3: 8 sonic damage
        - effect: A target who has P < 2 is reduced to 1 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) if they are [winded](scc.v1:mcdm.heroes.v1/rule.health/winded) after taking this damage.
          name: Effect
      feature_type: ability
      icon: ☠️
      keywords:
        - Area
        - Magic
      name: Awful Wail
      target: Each enemy in the area
      type: feature
      usage: '-'
    - effects:
        - effect: The ghost can move through creatures and objects at their usual speed, but can't end their turn inside a creature or object. The first time in a round that the ghost moves through a creature, that creature takes 2 corruption damage. The ghost doesn't take damage from being [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) into objects.
      feature_type: trait
      icon: ⭐️
      name: Corruptive Phasing
      type: feature
free_strike: 4
immunities:
    - Corruption 3
    - poison 3
intuition: 0
keywords:
    - Undead
level: 1
metadata:
    scc: mcdm.monsters.v1/monster.undead.1st-echelon.statblock/ghost
    source: mcdm.monsters.v1
might: -2
movement: Fly, hover
name: Ghost
organization: Leader
presence: 3
reason: 0
role: ""
size: 1M
speed: 6
stability: 1
stamina: "80"
type: statblock
```
