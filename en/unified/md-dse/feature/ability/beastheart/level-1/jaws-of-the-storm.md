---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: 2 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5
effects:
    - effect: Each target takes cold, fire, lightning, or sonic damage (your choice) equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The size of the [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) increases by 1.
feature_type: ability
file_basename: jaws-of-the-storm
file_dpath: feature/ability/beastheart/level-1
flavor: Your foes are torn by a tempest of primordial teeth and claws.
item_id: jaws-of-the-storm
item_name: Jaws of the Storm
keywords:
    - Area
    - Beastheart
    - Magic
level: "1"
name: Jaws of the Storm
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/jaws-of-the-storm
source: mcdm.beastheart.v1
subclass: spark
target: Each enemy in the area
type: ability
---

```ds-feature
distance: 2 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5
effects:
    - effect: Each target takes cold, fire, lightning, or sonic damage (your choice) equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: The size of the [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) increases by 1.
feature_type: ability
flavor: Your foes are torn by a tempest of primordial teeth and claws.
keywords:
    - Area
    - Beastheart
    - Magic
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    distance: 2 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5
    effects:
        - effect: Each target takes cold, fire, lightning, or sonic damage (your choice) equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: The size of the [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) increases by 1.
    flavor: Your foes are torn by a tempest of primordial teeth and claws.
    keywords:
        - Area
        - Beastheart
        - Magic
    level: "1"
    name: Jaws of the Storm
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/jaws-of-the-storm
    subclass: spark
    target: Each enemy in the area
    type: ability
name: Jaws of the Storm
target: Each enemy in the area
type: feature
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
