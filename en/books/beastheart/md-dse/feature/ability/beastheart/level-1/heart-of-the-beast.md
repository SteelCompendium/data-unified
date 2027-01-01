---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: Self
effects:
    - effect: You must spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina). Your partner gains [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries) as they leap out of your chest. Your partner [teleports](scc.v1:mcdm.heroes.v1/movement/teleport) to your space from any distance, even if they don't have [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) to you.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: Your partner can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
    - cost: Spend 1–5 Ferocity
      effect: Your partner gains additional [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to their [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score for each ferocity spent this way.
    - cost: Spend 5 Ferocity
      effect: You restore your dead partner to life with 1 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), even if their body was destroyed. They gain no [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) if you use this ability this way.
feature_type: ability
file_basename: heart-of-the-beast
file_dpath: feature/ability/beastheart/level-1
flavor: '"Better look away—this might not be pretty."'
item_id: heart-of-the-beast
item_name: Heart of the Beast
keywords:
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
level: "1"
name: Heart of the Beast
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/heart-of-the-beast
source: mcdm.beastheart.v1
target: Self
type: ability
---

```ds-feature
distance: Self
effects:
    - effect: You must spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina). Your partner gains [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries) as they leap out of your chest. Your partner [teleports](scc.v1:mcdm.heroes.v1/movement/teleport) to your space from any distance, even if they don't have [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) to you.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: Your partner can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
    - cost: Spend 1–5 Ferocity
      effect: Your partner gains additional [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to their [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score for each ferocity spent this way.
    - cost: Spend 5 Ferocity
      effect: You restore your dead partner to life with 1 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), even if their body was destroyed. They gain no [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) if you use this ability this way.
feature_type: ability
flavor: '"Better look away—this might not be pretty."'
keywords:
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    distance: Self
    effects:
        - effect: You must spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina). Your partner gains [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries) as they leap out of your chest. Your partner [teleports](scc.v1:mcdm.heroes.v1/movement/teleport) to your space from any distance, even if they don't have [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) to you.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: Your partner can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
        - cost: Spend 1–5 Ferocity
          effect: Your partner gains additional [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) equal to their [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score for each ferocity spent this way.
        - cost: Spend 5 Ferocity
          effect: You restore your dead partner to life with 1 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), even if their body was destroyed. They gain no [temporary Stamina](scc.v1:mcdm.heroes.v1/rule.health/temporary-stamina) if you use this ability this way.
    flavor: '"Better look away—this might not be pretty."'
    keywords:
        - Magic
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    level: "1"
    name: Heart of the Beast
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/heart-of-the-beast
    target: Self
    type: ability
name: Heart of the Beast
target: Self
type: feature
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
