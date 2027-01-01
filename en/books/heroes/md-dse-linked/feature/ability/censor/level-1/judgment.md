---
action_type: '[Maneuver](../../../../rule/combat/turn.md)'
class: censor
distance: '[Ranged](../../../../rule/combat/ranged.md) 10'
effects:
    - effect: The target is judged by you until the end of the encounter, you use this ability again, you willingly end this effect (no action required), or another [censor](../../../../class/censor.md) judges the target.
      name: Effect
    - effect: Whenever a creature judged by you uses a main action and is within your [line of effect](../../../../rule/combat/line-of-effect.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to deal holy damage equal to twice your [Presence](../../../../rule/character/presence.md) score to them.
    - effect: When a creature judged by you is reduced to 0 [Stamina](../../../../rule/health/stamina.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to use this ability against a new target.
    - effect: 'Additionally, you can spend 1 wrath to take one of the following free [triggered actions](../../../../rule/combat/triggered-action.md):'
    - effect: |-
        - When an [adjacent](../../../../rule/combat/adjacent.md) creature judged by you starts to [shift](../../../../movement/shifting.md), you make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against them and their [speed](../../../../rule/character/speed.md) becomes 0 until the end of the current [turn](../../../../rule/combat/turn.md), preventing them from [shifting](../../../../movement/shifting.md).
        - When a creature judged by you within 10 squares makes a [power roll](../../../../rule/dice/power-roll.md), you cause them to take a [bane](../../../../rule/dice/bane.md) on the roll.
        - When a creature judged by you within 10 squares uses an ability with a [potency](../../../../rule/character/potency.md) that targets only one creature, the [potency](../../../../rule/character/potency.md) is reduced by 1 for that creature.
        - If you damage a creature judged by you with a [melee](../../../../rule/combat/melee.md) ability, the creature is [taunted](../../../../condition/taunted.md) by you until the end of their next [turn](../../../../rule/combat/turn.md).
    - effect: You can choose only one free [triggered action](../../../../rule/combat/triggered-action.md) option at a time, even if multiple options are triggered by the same effect.
feature_type: ability
file_basename: judgment
file_dpath: feature/ability/censor/level-1
flavor: You utter a prayer that outlines your foe in holy energy.
item_id: judgment
item_name: Judgment
keywords:
    - Magic
    - '[Ranged](../../../../rule/combat/ranged.md)'
level: "1"
name: Judgment
scc: mcdm.heroes.v1/feature.ability.censor.level-1/judgment
source: mcdm.heroes.v1
target: One enemy
type: ability
---

```ds-feature
distance: '[Ranged](../../../../rule/combat/ranged.md) 10'
effects:
    - effect: The target is judged by you until the end of the encounter, you use this ability again, you willingly end this effect (no action required), or another [censor](../../../../class/censor.md) judges the target.
      name: Effect
    - effect: Whenever a creature judged by you uses a main action and is within your [line of effect](../../../../rule/combat/line-of-effect.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to deal holy damage equal to twice your [Presence](../../../../rule/character/presence.md) score to them.
    - effect: When a creature judged by you is reduced to 0 [Stamina](../../../../rule/health/stamina.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to use this ability against a new target.
    - effect: 'Additionally, you can spend 1 wrath to take one of the following free [triggered actions](../../../../rule/combat/triggered-action.md):'
    - effect: |-
        - When an [adjacent](../../../../rule/combat/adjacent.md) creature judged by you starts to [shift](../../../../movement/shifting.md), you make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against them and their [speed](../../../../rule/character/speed.md) becomes 0 until the end of the current [turn](../../../../rule/combat/turn.md), preventing them from [shifting](../../../../movement/shifting.md).
        - When a creature judged by you within 10 squares makes a [power roll](../../../../rule/dice/power-roll.md), you cause them to take a [bane](../../../../rule/dice/bane.md) on the roll.
        - When a creature judged by you within 10 squares uses an ability with a [potency](../../../../rule/character/potency.md) that targets only one creature, the [potency](../../../../rule/character/potency.md) is reduced by 1 for that creature.
        - If you damage a creature judged by you with a [melee](../../../../rule/combat/melee.md) ability, the creature is [taunted](../../../../condition/taunted.md) by you until the end of their next [turn](../../../../rule/combat/turn.md).
    - effect: You can choose only one free [triggered action](../../../../rule/combat/triggered-action.md) option at a time, even if multiple options are triggered by the same effect.
feature_type: ability
flavor: You utter a prayer that outlines your foe in holy energy.
keywords:
    - Magic
    - '[Ranged](../../../../rule/combat/ranged.md)'
metadata:
    action_type: '[Maneuver](../../../../rule/combat/turn.md)'
    class: censor
    distance: '[Ranged](../../../../rule/combat/ranged.md) 10'
    effects:
        - effect: The target is judged by you until the end of the encounter, you use this ability again, you willingly end this effect (no action required), or another [censor](../../../../class/censor.md) judges the target.
          name: Effect
        - effect: Whenever a creature judged by you uses a main action and is within your [line of effect](../../../../rule/combat/line-of-effect.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to deal holy damage equal to twice your [Presence](../../../../rule/character/presence.md) score to them.
        - effect: When a creature judged by you is reduced to 0 [Stamina](../../../../rule/health/stamina.md), you can use a free [triggered action](../../../../rule/combat/triggered-action.md) to use this ability against a new target.
        - effect: 'Additionally, you can spend 1 wrath to take one of the following free [triggered actions](../../../../rule/combat/triggered-action.md):'
        - effect: |-
            - When an [adjacent](../../../../rule/combat/adjacent.md) creature judged by you starts to [shift](../../../../movement/shifting.md), you make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against them and their [speed](../../../../rule/character/speed.md) becomes 0 until the end of the current [turn](../../../../rule/combat/turn.md), preventing them from [shifting](../../../../movement/shifting.md).
            - When a creature judged by you within 10 squares makes a [power roll](../../../../rule/dice/power-roll.md), you cause them to take a [bane](../../../../rule/dice/bane.md) on the roll.
            - When a creature judged by you within 10 squares uses an ability with a [potency](../../../../rule/character/potency.md) that targets only one creature, the [potency](../../../../rule/character/potency.md) is reduced by 1 for that creature.
            - If you damage a creature judged by you with a [melee](../../../../rule/combat/melee.md) ability, the creature is [taunted](../../../../condition/taunted.md) by you until the end of their next [turn](../../../../rule/combat/turn.md).
        - effect: You can choose only one free [triggered action](../../../../rule/combat/triggered-action.md) option at a time, even if multiple options are triggered by the same effect.
    flavor: You utter a prayer that outlines your foe in holy energy.
    keywords:
        - Magic
        - '[Ranged](../../../../rule/combat/ranged.md)'
    level: "1"
    name: Judgment
    scc: mcdm.heroes.v1/feature.ability.censor.level-1/judgment
    target: One enemy
    type: ability
name: Judgment
target: One enemy
type: feature
usage: '[Maneuver](../../../../rule/combat/turn.md)'
```
