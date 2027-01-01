---
agility: 1
ev: 7 for four minions
file_basename: troll-limbjumble
file_dpath: monster/troll/statblock
free_strike: 3
intuition: -1
item_id: troll-limbjumble
item_name: Troll Limbjumble
keywords:
    - Troll
level: 5
might: 3
name: Troll Limbjumble
organization: Minion
presence: -1
reason: -2
role: Hexer
scc: mcdm.monsters.v1/monster.troll.statblock/troll-limbjumble
size: 1S
source: mcdm.monsters.v1
speed: 5
stability: 0
stamina: "8"
type: statblock
weaknesses:
    - Acid 8
    - fire 8
with_captain: Gain an edge on strikes
---

```ds-sb
agility: 1
ev: 7 for four minions
features:
    - ability_type: Signature Ability
      distance: Melee 1
      effects:
        - roll: Power Roll + 3
          tier1: 3 damage; A < 2 [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier2: 5 damage; A < 3 [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier3: 6 damage; [prone](scc.v1:mcdm.heroes.v1/condition/prone)
        - effect: If a target made [prone](scc.v1:mcdm.heroes.v1/condition/prone) this way is already [prone](scc.v1:mcdm.heroes.v1/condition/prone), they are [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) instead.
          name: Effect
      feature_type: ability
      icon: "\U0001F5E1"
      keywords:
        - Melee
        - Strike
        - Weapon
      name: Arm and a Leg
      target: One creature or object per minion
      type: feature
      usage: Main action
    - effects:
        - effect: At the start of each of the limbjumble's [squad](scc.v1:mcdm.monsters.v1/rule.monster/squad)'s turns, the squad's [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) pool increases as if each limbjumble were at full [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina).
      feature_type: trait
      icon: ⭐️
      name: Hyper-Regeneration
      type: feature
free_strike: 3
intuition: -1
keywords:
    - Troll
level: 5
metadata:
    scc: mcdm.monsters.v1/monster.troll.statblock/troll-limbjumble
    source: mcdm.monsters.v1
might: 3
name: Troll Limbjumble
organization: Minion
presence: -1
reason: -2
role: Hexer
size: 1S
speed: 5
stability: 0
stamina: "8"
type: statblock
weaknesses:
    - Acid 8
    - fire 8
with_captain: Gain an edge on strikes
```
