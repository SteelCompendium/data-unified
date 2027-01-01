---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: tactician
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: The target is marked by you until the end of the encounter, until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), or until you use this ability again. You can willingly end your mark on a creature (no action required), and if another [tactician](scc.v1:mcdm.heroes.v1/class/tactician) marks a creature, your mark on that creature ends. When a creature marked by you is reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), you can use a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) to mark a new target within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance).
      name: Effect
    - effect: You can initially mark only one creature using this ability, though other [tactician](scc.v1:mcdm.heroes.v1/class/tactician) abilities allow you to mark additional creatures at the same time. The mastermind [tactical doctrine](scc.v1:mcdm.heroes.v1/feature.tactician.level-1/tactical-doctrine)'s [Anticipation](scc.v1:mcdm.heroes.v1/feature.tactician.level-5/anticipation) feature allows you to target additional creatures with this ability starting at 5th level.
    - effect: 'While a creature marked by you is within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect), you and allies within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) on [power rolls](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) made against that creature. Additionally, whenever you or any ally uses an ability to deal [rolled damage](scc.v1:mcdm.heroes.v1/rule.damage/rolled-damage) to a creature marked by you, you can spend 1 focus to gain one of the following benefits as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action):'
    - effect: |-
        - The ability deals extra damage equal to twice your [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason) score.
        - The creature dealing the damage can spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
        - The creature dealing the damage can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to your [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason) score.
        - If you damage a creature marked by you with a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) ability, the creature is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) by you until the end of their next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
    - effect: You can't gain more than one benefit from the same trigger.
feature_type: ability
file_basename: mark
file_dpath: feature/ability/tactician/level-1
flavor: You draw your allies' attention to a specific foe—with devastating effect.
item_id: mark
item_name: Mark
keywords:
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
level: "1"
name: Mark
scc: mcdm.heroes.v1/feature.ability.tactician.level-1/mark
source: mcdm.heroes.v1
target: One creature
type: ability
---

```ds-feature
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: The target is marked by you until the end of the encounter, until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), or until you use this ability again. You can willingly end your mark on a creature (no action required), and if another [tactician](scc.v1:mcdm.heroes.v1/class/tactician) marks a creature, your mark on that creature ends. When a creature marked by you is reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), you can use a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) to mark a new target within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance).
      name: Effect
    - effect: You can initially mark only one creature using this ability, though other [tactician](scc.v1:mcdm.heroes.v1/class/tactician) abilities allow you to mark additional creatures at the same time. The mastermind [tactical doctrine](scc.v1:mcdm.heroes.v1/feature.tactician.level-1/tactical-doctrine)'s [Anticipation](scc.v1:mcdm.heroes.v1/feature.tactician.level-5/anticipation) feature allows you to target additional creatures with this ability starting at 5th level.
    - effect: 'While a creature marked by you is within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect), you and allies within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) on [power rolls](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) made against that creature. Additionally, whenever you or any ally uses an ability to deal [rolled damage](scc.v1:mcdm.heroes.v1/rule.damage/rolled-damage) to a creature marked by you, you can spend 1 focus to gain one of the following benefits as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action):'
    - effect: |-
        - The ability deals extra damage equal to twice your [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason) score.
        - The creature dealing the damage can spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
        - The creature dealing the damage can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to your [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason) score.
        - If you damage a creature marked by you with a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) ability, the creature is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) by you until the end of their next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
    - effect: You can't gain more than one benefit from the same trigger.
feature_type: ability
flavor: You draw your allies' attention to a specific foe—with devastating effect.
keywords:
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: tactician
    distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
    effects:
        - effect: The target is marked by you until the end of the encounter, until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), or until you use this ability again. You can willingly end your mark on a creature (no action required), and if another [tactician](scc.v1:mcdm.heroes.v1/class/tactician) marks a creature, your mark on that creature ends. When a creature marked by you is reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), you can use a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) to mark a new target within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance).
          name: Effect
        - effect: You can initially mark only one creature using this ability, though other [tactician](scc.v1:mcdm.heroes.v1/class/tactician) abilities allow you to mark additional creatures at the same time. The mastermind [tactical doctrine](scc.v1:mcdm.heroes.v1/feature.tactician.level-1/tactical-doctrine)'s [Anticipation](scc.v1:mcdm.heroes.v1/feature.tactician.level-5/anticipation) feature allows you to target additional creatures with this ability starting at 5th level.
        - effect: 'While a creature marked by you is within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect), you and allies within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) on [power rolls](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) made against that creature. Additionally, whenever you or any ally uses an ability to deal [rolled damage](scc.v1:mcdm.heroes.v1/rule.damage/rolled-damage) to a creature marked by you, you can spend 1 focus to gain one of the following benefits as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action):'
        - effect: |-
            - The ability deals extra damage equal to twice your [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason) score.
            - The creature dealing the damage can spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
            - The creature dealing the damage can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to your [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason) score.
            - If you damage a creature marked by you with a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) ability, the creature is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) by you until the end of their next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
        - effect: You can't gain more than one benefit from the same trigger.
    flavor: You draw your allies' attention to a specific foe—with devastating effect.
    keywords:
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    level: "1"
    name: Mark
    scc: mcdm.heroes.v1/feature.ability.tactician.level-1/mark
    target: One creature
    type: ability
name: Mark
target: One creature
type: feature
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
