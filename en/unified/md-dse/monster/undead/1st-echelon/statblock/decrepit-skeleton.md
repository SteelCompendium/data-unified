---
agility: 2
ev: 3 for four minions
file_basename: decrepit-skeleton
file_dpath: monster/undead/1st-echelon/statblock
free_strike: 2
immunities:
    - Corruption 1
    - poison 1
intuition: 0
item_id: decrepit-skeleton
item_name: Decrepit Skeleton
keywords:
    - Undead
    - Soulless
level: 1
might: 0
name: Decrepit Skeleton
organization: Minion
presence: -2
reason: -2
role: Artillery
scc: mcdm.monsters.v1/monster.undead.1st-echelon.statblock/decrepit-skeleton
size: 1M
source: mcdm.monsters.v1
speed: 5
stability: 0
stamina: "3"
type: statblock
with_captain: Gain an edge on strikes
---

```ds-sb
agility: 2
ev: 3 for four minions
features:
    - ability_type: Signature Ability
      distance: Ranged 10
      effects:
        - roll: Power Roll + 2
          tier1: 2 damage
          tier2: 4 damage
          tier3: 5 damage
        - effect: The decrepit skeleton chooses one other target within distance, who takes 1 damage.
          name: Effect
      feature_type: ability
      icon: "\U0001F3F9"
      keywords:
        - Ranged
        - Strike
        - Weapon
      name: Bone Bow
      target: One creature or object per minion
      type: feature
      usage: Main action
    - effects:
        - effect: When the decrepit skeleton is reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), their space is [difficult terrain](scc.v1:mcdm.heroes.v1/movement/difficult-terrain). The first time any enemy enters this space, they take 1 damage and the effect ends.
      feature_type: trait
      icon: ⭐️
      name: Bonetrops
      type: feature
free_strike: 2
immunities:
    - Corruption 1
    - poison 1
intuition: 0
keywords:
    - Undead
    - Soulless
level: 1
metadata:
    scc: mcdm.monsters.v1/monster.undead.1st-echelon.statblock/decrepit-skeleton
    source: mcdm.monsters.v1
might: 0
name: Decrepit Skeleton
organization: Minion
presence: -2
reason: -2
role: Artillery
size: 1M
speed: 5
stability: 0
stamina: "3"
type: statblock
with_captain: Gain an edge on strikes
```
