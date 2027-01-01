---
action_type: '[Maneuver](../../../../rule/combat/turn.md)'
class: tactician
distance: '[Ranged](../../../../rule/combat/ranged.md) 10'
effects:
    - effect: The target is marked by you until the end of the encounter, until you are [dying](../../../../rule/health/dying.md), or until you use this ability again. You can willingly end your mark on a creature (no action required), and if another [tactician](../../../../class/tactician.md) marks a creature, your mark on that creature ends. When a creature marked by you is reduced to 0 [Stamina](../../../../rule/health/stamina.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to mark a new target within [distance](../../../../rule/combat/distance.md).
      name: Effect
    - effect: You can initially mark only one creature using this ability, though other [tactician](../../../../class/tactician.md) abilities allow you to mark additional creatures at the same time. The mastermind [tactical doctrine](../../../tactician/level-1/tactical-doctrine.md)'s [Anticipation](../../../tactician/level-5/anticipation.md) feature allows you to target additional creatures with this ability starting at 5th level.
    - effect: 'While a creature marked by you is within your [line of effect](../../../../rule/combat/line-of-effect.md), you and allies within your [line of effect](../../../../rule/combat/line-of-effect.md) gain an [edge](../../../../rule/dice/edge.md) on [power rolls](../../../../rule/dice/power-roll.md) made against that creature. Additionally, whenever you or any ally uses an ability to deal [rolled damage](../../../../rule/damage/rolled-damage.md) to a creature marked by you, you can spend 1 focus to gain one of the following benefits as a free [triggered action](../../../../rule/combat/triggered-action.md):'
    - effect: |-
        - The ability deals extra damage equal to twice your [Reason](../../../../rule/character/reason.md) score.
        - The creature dealing the damage can spend a [Recovery](../../../../rule/health/recoveries.md).
        - The creature dealing the damage can [shift](../../../../movement/shifting.md) up to a number of squares equal to your [Reason](../../../../rule/character/reason.md) score.
        - If you damage a creature marked by you with a [melee](../../../../rule/combat/melee.md) ability, the creature is [taunted](../../../../condition/taunted.md) by you until the end of their next [turn](../../../../rule/combat/turn.md).
    - effect: You can't gain more than one benefit from the same trigger.
feature_type: ability
file_basename: mark
file_dpath: feature/ability/tactician/level-1
flavor: You draw your allies' attention to a specific foe—with devastating effect.
item_id: mark
item_name: Mark
keywords:
    - '[Ranged](../../../../rule/combat/ranged.md)'
level: "1"
name: Mark
scc: mcdm.heroes.v1/feature.ability.tactician.level-1/mark
source: mcdm.heroes.v1
target: One creature
type: ability
---

```ds-feature
distance: '[Ranged](../../../../rule/combat/ranged.md) 10'
effects:
    - effect: The target is marked by you until the end of the encounter, until you are [dying](../../../../rule/health/dying.md), or until you use this ability again. You can willingly end your mark on a creature (no action required), and if another [tactician](../../../../class/tactician.md) marks a creature, your mark on that creature ends. When a creature marked by you is reduced to 0 [Stamina](../../../../rule/health/stamina.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to mark a new target within [distance](../../../../rule/combat/distance.md).
      name: Effect
    - effect: You can initially mark only one creature using this ability, though other [tactician](../../../../class/tactician.md) abilities allow you to mark additional creatures at the same time. The mastermind [tactical doctrine](../../../tactician/level-1/tactical-doctrine.md)'s [Anticipation](../../../tactician/level-5/anticipation.md) feature allows you to target additional creatures with this ability starting at 5th level.
    - effect: 'While a creature marked by you is within your [line of effect](../../../../rule/combat/line-of-effect.md), you and allies within your [line of effect](../../../../rule/combat/line-of-effect.md) gain an [edge](../../../../rule/dice/edge.md) on [power rolls](../../../../rule/dice/power-roll.md) made against that creature. Additionally, whenever you or any ally uses an ability to deal [rolled damage](../../../../rule/damage/rolled-damage.md) to a creature marked by you, you can spend 1 focus to gain one of the following benefits as a free [triggered action](../../../../rule/combat/triggered-action.md):'
    - effect: |-
        - The ability deals extra damage equal to twice your [Reason](../../../../rule/character/reason.md) score.
        - The creature dealing the damage can spend a [Recovery](../../../../rule/health/recoveries.md).
        - The creature dealing the damage can [shift](../../../../movement/shifting.md) up to a number of squares equal to your [Reason](../../../../rule/character/reason.md) score.
        - If you damage a creature marked by you with a [melee](../../../../rule/combat/melee.md) ability, the creature is [taunted](../../../../condition/taunted.md) by you until the end of their next [turn](../../../../rule/combat/turn.md).
    - effect: You can't gain more than one benefit from the same trigger.
feature_type: ability
flavor: You draw your allies' attention to a specific foe—with devastating effect.
keywords:
    - '[Ranged](../../../../rule/combat/ranged.md)'
metadata:
    action_type: '[Maneuver](../../../../rule/combat/turn.md)'
    class: tactician
    distance: '[Ranged](../../../../rule/combat/ranged.md) 10'
    effects:
        - effect: The target is marked by you until the end of the encounter, until you are [dying](../../../../rule/health/dying.md), or until you use this ability again. You can willingly end your mark on a creature (no action required), and if another [tactician](../../../../class/tactician.md) marks a creature, your mark on that creature ends. When a creature marked by you is reduced to 0 [Stamina](../../../../rule/health/stamina.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to mark a new target within [distance](../../../../rule/combat/distance.md).
          name: Effect
        - effect: You can initially mark only one creature using this ability, though other [tactician](../../../../class/tactician.md) abilities allow you to mark additional creatures at the same time. The mastermind [tactical doctrine](../../../tactician/level-1/tactical-doctrine.md)'s [Anticipation](../../../tactician/level-5/anticipation.md) feature allows you to target additional creatures with this ability starting at 5th level.
        - effect: 'While a creature marked by you is within your [line of effect](../../../../rule/combat/line-of-effect.md), you and allies within your [line of effect](../../../../rule/combat/line-of-effect.md) gain an [edge](../../../../rule/dice/edge.md) on [power rolls](../../../../rule/dice/power-roll.md) made against that creature. Additionally, whenever you or any ally uses an ability to deal [rolled damage](../../../../rule/damage/rolled-damage.md) to a creature marked by you, you can spend 1 focus to gain one of the following benefits as a free [triggered action](../../../../rule/combat/triggered-action.md):'
        - effect: |-
            - The ability deals extra damage equal to twice your [Reason](../../../../rule/character/reason.md) score.
            - The creature dealing the damage can spend a [Recovery](../../../../rule/health/recoveries.md).
            - The creature dealing the damage can [shift](../../../../movement/shifting.md) up to a number of squares equal to your [Reason](../../../../rule/character/reason.md) score.
            - If you damage a creature marked by you with a [melee](../../../../rule/combat/melee.md) ability, the creature is [taunted](../../../../condition/taunted.md) by you until the end of their next [turn](../../../../rule/combat/turn.md).
        - effect: You can't gain more than one benefit from the same trigger.
    flavor: You draw your allies' attention to a specific foe—with devastating effect.
    keywords:
        - '[Ranged](../../../../rule/combat/ranged.md)'
    level: "1"
    name: Mark
    scc: mcdm.heroes.v1/feature.ability.tactician.level-1/mark
    target: One creature
    type: ability
name: Mark
target: One creature
type: feature
usage: '[Maneuver](../../../../rule/combat/turn.md)'
```
