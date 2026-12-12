---
agility: -2
ev: "44"
file_basename: servok-miner
file_dpath: monster/valok/statblock
free_strike: 9
intuition: -1
item_id: servok-miner
item_name: Servok Miner
keywords:
    - Construct
    - Servok
    - Soulless
    - Valok
level: 9
might: 4
movement: Burrow, climb
name: Servok Miner
organization: Elite
presence: -5
reason: -4
role: Controller
scc: mcdm.monsters.v1/monster.valok.statblock/servok-miner
size: "2"
source: mcdm.monsters.v1
speed: 5
stability: 6
stamina: "200"
type: statblock
---

```ds-sb
agility: -2
ev: "44"
features:
    - ability_type: Signature Ability
      distance: Melee 2
      effects:
        - roll: Power Roll + 4
          tier1: 13 damage; M < 2 [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier2: 18 damage; M < 3 [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier3: 22 damage; [prone](scc.v1:mcdm.heroes.v1/condition/prone); M < 4 [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends)
        - effect: In suitably soft ground, a target [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) this way is entrenched in a 1-square-deep hole.
          name: Effect
      feature_type: ability
      icon: "\U0001F5E1"
      keywords:
        - Melee
        - Strike
        - Weapon
      name: Drill Press
      target: Two creatures or objects
      type: feature
      usage: Main action
    - cost: 3 Malice
      distance: 4 cube within 1
      effects:
        - effect: Each target makes an **Agility test**.
          name: Effect
          tier1: 14 damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; the miner's allies have concealment from the target (save ends)
          tier2: 11 damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
          tier3: 7 damage
        - effect: The area is [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain).
      feature_type: ability
      icon: "\U0001F533"
      keywords:
        - Area
      name: Unload Rocks
      target: Each enemy and object in the area
      type: feature
      usage: Main action
    - cost: 5 Malice
      distance: 20 x 1 line within 1
      effects:
        - effect: A 5-square-deep fissure opens along the ground in the area. Each ally in the area can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) into the nearest unoccupied space outside the fissure. Each target makes an **Agility test**.
          name: Effect
          tier1: 14 damage; the target falls into the fissure, and is [prone](scc.v1:mcdm.heroes.v1/condition/prone) and can't stand (EoT)
          tier2: 11 damage; the target is [prone](scc.v1:mcdm.heroes.v1/condition/prone) and hanging onto the edge of the fissure
          tier3: 7 damage; the target can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) into the nearest unoccupied space outside the fissure
      feature_type: ability
      icon: "\U0001F533"
      keywords:
        - Area
      name: Break Ground
      target: Each enemy and object in the area
      type: feature
      usage: Maneuver
    - cost: 2 Malice
      distance: Self
      effects:
        - effect: Until the end of the round, dust and dirt billow in a 2 burst around the miner's initial space. While the miner is in the area, they ignore the nondamaging effects of any strike made against them, including the triggering strike.
          name: Effect
      feature_type: ability
      icon: ❗️
      keywords:
        - Area
      name: Miner Inconvenience
      target: Self
      trigger: The miner is targeted by a strike.
      type: feature
      usage: Triggered Action
    - effects:
        - effect: The miner can burrow through stone and metal. When the miner burrows, they create a stable size 2 tunnel in their wake.
      feature_type: trait
      icon: ⭐️
      name: Valiar Tunneler
      type: feature
    - effects:
        - effect: The miner ignores [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain), and their abilities deal an extra 15 damage to objects.
      feature_type: trait
      icon: ⭐️
      name: Servok Siege Machine
      type: feature
    - effects:
        - effect: The miner's shape can't be changed by any external effect.
      feature_type: trait
      icon: ⭐️
      name: Crafted to Perfection
      type: feature
    - effects:
        - effect: While the miner isn't [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding), [weakened](scc.v1:mcdm.heroes.v1/condition/weakened), or [winded](scc.v1:mcdm.heroes.v1/rule.health/winded), any power roll made against them is automatically a tier 1 outcome. A critical hit still grants its additional main action.
      feature_type: trait
      icon: ⭐️
      name: Valiar Might
      type: feature
free_strike: 9
intuition: -1
keywords:
    - Construct
    - Servok
    - Soulless
    - Valok
level: 9
metadata:
    scc: mcdm.monsters.v1/monster.valok.statblock/servok-miner
    source: mcdm.monsters.v1
might: 4
movement: Burrow, climb
name: Servok Miner
organization: Elite
presence: -5
reason: -4
role: Controller
size: "2"
speed: 5
stability: 6
stamina: "200"
type: statblock
```
