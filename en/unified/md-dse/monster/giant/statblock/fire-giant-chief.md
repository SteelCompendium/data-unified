---
agility: 3
ev: "44"
file_basename: fire-giant-chief
file_dpath: monster/giant/statblock
free_strike: 9
immunities:
    - Fire 10
intuition: 2
item_id: fire-giant-chief
item_name: Fire Giant Chief
keywords:
    - Fire Giant
    - Giant
level: 9
might: 5
name: Fire Giant Chief
organization: Leader
presence: 3
reason: 0
scc: mcdm.monsters.v1/monster.giant.statblock/fire-giant-chief
size: "5"
source: mcdm.monsters.v1
speed: 10
stability: 10
stamina: "240"
type: statblock
---

```ds-sb
agility: 3
ev: "44"
features:
    - ability_type: Signature Ability
      distance: 3 cube within 4
      effects:
        - effect: Each target makes either an **Agility test** or an **Intuition test**.
          name: Effect
          tier1: 18 fire damage; [prone](scc.v1:mcdm.heroes.v1/condition/prone); [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
          tier2: 14 fire damage; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier3: 9 fire damage
      feature_type: ability
      icon: "\U0001F533"
      keywords:
        - Area
        - Ranged
        - Weapon
      name: Roiling Fist
      target: Each enemy and object in the area
      type: feature
      usage: Main action
    - distance: Melee 4
      effects:
        - roll: Power Roll + 5
          tier1: 14 damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 5; A < 3 9 fire damage
          tier2: 19 damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 10; A < 4 9 fire damage
          tier3: 23 damage; [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 15; A < 5 9 fire damage
      feature_type: ability
      icon: "\U0001F5E1"
      keywords:
        - Charge
        - Melee
        - Strike
        - Weapon
      name: Burning Kick
      target: Two creatures or objects
      type: feature
      usage: Main action
    - cost: 3 Malice
      distance: 3 cube within 10
      effects:
        - roll: Power Roll + 5
          tier1: 5 fire damage; M < 3 vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 3
          tier2: 7 fire damage; M < 4 vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
          tier3: 9 fire damage; M < 5 vertical [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 5
      feature_type: ability
      icon: "\U0001F533"
      keywords:
        - Area
        - Ranged
      name: Lava Pillar
      target: Each enemy and object in the area
      type: feature
      usage: Maneuver
    - cost: 1 Malice
      distance: Ranged 12
      effects:
        - effect: The strike has a double edge and deals an extra 10 fire damage.
          name: Effect
      feature_type: ability
      icon: ❗️
      keywords:
        - Ranged
      name: Fuel the Fire
      target: The triggering ally
      trigger: A fire giant ally within distance makes a strike.
      type: feature
      usage: Triggered action
    - cost: Villain Action 1
      distance: 10 burst
      effects:
        - effect: Each target [shifts](scc.v1:mcdm.heroes.v1/movement/shifting) up to their speed and can make a [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike). Any enemy who takes damage from a [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike) this way and who has A < 4 is burning (save ends). A burning enemy takes 1d6 fire damage at the start of each of their turns.
          name: Effect
      feature_type: ability
      icon: ☠️
      keywords:
        - Area
      name: Forward!
      target: Self and each ally in the area
      type: feature
      usage: '-'
    - cost: Villain Action 2
      distance: Ranged 15
      effects:
        - effect: The chief [shifts](scc.v1:mcdm.heroes.v1/movement/shifting) up to 10 squares. Five fire giant fireballers then arrive in unoccupied spaces within distance.
          name: Effect
      feature_type: ability
      icon: ☠️
      keywords:
        - Ranged
      name: Burning Legion
      target: Special
      type: feature
      usage: '-'
    - cost: Villain Action 3
      distance: 10 burst
      effects:
        - effect: Each target unleashes a wave of fire, and each enemy within 2 squares of any target makes an Agility test. An enemy affected by two targets takes a bane on the test, while an enemy affected by three or more targets has a double bane.
          name: Effect
          tier1: 18 fire damage
          tier2: 14 fire damage
          tier3: 9 fire damage
      feature_type: ability
      icon: ☠️
      keywords:
        - Area
      name: All to Cinders
      target: Self and each fire giant ally in the area
      type: feature
      usage: '-'
    - effects:
        - effect: Whenever an [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) enemy [grabs](scc.v1:mcdm.heroes.v1/condition/grabbed) the chief or uses a melee ability against them, that enemy takes 9 fire damage, and if they have M < 4 they are [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      feature_type: trait
      icon: ⭐️
      name: Scorching Skin
      type: feature
free_strike: 9
immunities:
    - Fire 10
intuition: 2
keywords:
    - Fire Giant
    - Giant
level: 9
metadata:
    scc: mcdm.monsters.v1/monster.giant.statblock/fire-giant-chief
    source: mcdm.monsters.v1
might: 5
name: Fire Giant Chief
organization: Leader
presence: 3
reason: 0
role: ""
size: "5"
speed: 10
stability: 10
stamina: "240"
type: statblock
```
