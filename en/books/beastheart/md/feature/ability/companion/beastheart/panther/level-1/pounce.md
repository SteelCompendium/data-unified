---
action_type: Maneuver
class: beastheart
companion: panther
distance: Melee 1
effects:
    - effect: The target takes damage equal to 3 + the panther's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and if they have M < AVERAGE, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The panther can [jump](scc.v1:mcdm.heroes.v1/movement/jump) up to a number of squares equal to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed) before using this ability. If they jump at least 1 square in this way, a target who has M < STRONG is knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
flavor: The panther bunches up, then uncoils into a deadly leap.
keywords:
    - Companion
    - Melee
    - Weapon
level: "1"
name: Pounce
scc: mcdm.beastheart.v1/feature.ability.companion.beastheart.panther.level-1/pounce
subtype: signature
target: One enemy
type: ability
---

*The panther bunches up, then uncoils into a deadly leap.*

| **Companion, Melee, Weapon** |     **Maneuver** |
|------------------------------|-----------------:|
| **📏 Melee 1**               | **🎯 One enemy** |

**Effect:** The target takes damage equal to 3 + the panther's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and if they have M < AVERAGE, they are knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).

**Spend 1 Ferocity:** The panther can [jump](scc.v1:mcdm.heroes.v1/movement/jump) up to a number of squares equal to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed) before using this ability. If they jump at least 1 square in this way, a target who has M < STRONG is knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone).
