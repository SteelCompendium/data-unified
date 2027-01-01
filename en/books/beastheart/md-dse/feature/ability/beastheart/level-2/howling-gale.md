---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
cost_amount: "5"
cost_resource: Ferocity
distance: 3 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 6 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1
      tier2: 9 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
      tier3: 13 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
    - effect: Until the end of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), you and your companion can [fly](scc.v1:mcdm.heroes.v1/movement/fly) and gain a +3 [bonus](scc.v1:mcdm.heroes.v1/rule.dice/bonuses-and-penalties) to [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
      name: Effect
feature_type: ability
file_basename: howling-gale
file_dpath: feature/ability/beastheart/level-2
flavor: A blizzard or thunderstorm sends foes flying and lifts you like a feather.
item_id: howling-gale
item_name: Howling Gale
keywords:
    - Area
    - Companion
    - Magic
level: "2"
name: Howling Gale
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/howling-gale
source: mcdm.beastheart.v1
subclass: spark
target: Each enemy in the area
tier1: 6 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1
tier2: 9 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
tier3: 13 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
type: ability
---

```ds-feature
cost: 5 Ferocity
distance: 3 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 6 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1
      tier2: 9 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
      tier3: 13 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
    - effect: Until the end of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), you and your companion can [fly](scc.v1:mcdm.heroes.v1/movement/fly) and gain a +3 [bonus](scc.v1:mcdm.heroes.v1/rule.dice/bonuses-and-penalties) to [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
      name: Effect
feature_type: ability
flavor: A blizzard or thunderstorm sends foes flying and lifts you like a feather.
keywords:
    - Area
    - Companion
    - Magic
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 5 Ferocity
    distance: 3 [cube](scc.v1:mcdm.heroes.v1/rule.combat/cube) within 5
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 6 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1
          tier2: 9 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
          tier3: 13 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
        - effect: Until the end of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), you and your companion can [fly](scc.v1:mcdm.heroes.v1/movement/fly) and gain a +3 [bonus](scc.v1:mcdm.heroes.v1/rule.dice/bonuses-and-penalties) to [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
          name: Effect
    flavor: A blizzard or thunderstorm sends foes flying and lifts you like a feather.
    keywords:
        - Area
        - Companion
        - Magic
    level: "2"
    name: Howling Gale
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/howling-gale
    subclass: spark
    target: Each enemy in the area
    tier1: 6 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1
    tier2: 9 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2
    tier3: 13 cold or sonic damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4
    type: ability
name: Howling Gale
target: Each enemy in the area
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
