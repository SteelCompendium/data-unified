---
action_type: Maneuver
class: beastheart
companion: elemental-spark
distance: Melee 1
effects:
    - effect: The target takes lightning damage equal to 2 + the spark's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) increases to [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 5.
feature_type: ability
file_basename: static-shock
file_dpath: feature/ability/companion/beastheart/elemental-spark/level-1
flavor: An arc of lightning crackles from the spark.
item_id: static-shock
item_name: Static Shock
keywords:
    - Companion
    - Magic
    - Melee
level: "1"
name: Static Shock
scc: mcdm.beastheart.v1/feature.ability.companion.beastheart.elemental-spark.level-1/static-shock
source: mcdm.beastheart.v1
subtype: signature
target: One creature or object
type: ability
---

```ds-feature
distance: Melee 1
effects:
    - effect: The target takes lightning damage equal to 2 + the spark's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) increases to [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 5.
feature_type: ability
flavor: An arc of lightning crackles from the spark.
keywords:
    - Companion
    - Magic
    - Melee
metadata:
    action_type: Maneuver
    class: beastheart
    companion: elemental-spark
    distance: Melee 1
    effects:
        - effect: The target takes lightning damage equal to 2 + the spark's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: The [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) increases to [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 5.
    flavor: An arc of lightning crackles from the spark.
    keywords:
        - Companion
        - Magic
        - Melee
    level: "1"
    name: Static Shock
    scc: mcdm.beastheart.v1/feature.ability.companion.beastheart.elemental-spark.level-1/static-shock
    subtype: signature
    target: One creature or object
    type: ability
name: Static Shock
target: One creature or object
type: feature
usage: Maneuver
```
