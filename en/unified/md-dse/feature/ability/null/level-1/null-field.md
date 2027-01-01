---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: "null"
distance: 1 [aura](scc.v1:mcdm.heroes.v1/rule.combat/aura)
effects:
    - effect: Each target reduces their [potencies](scc.v1:mcdm.heroes.v1/rule.character/potency) by 1.
      name: Effect
    - effect: 'Once as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver) on each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn), you can spend 1 discipline and give your [Null Field](scc.v1:mcdm.heroes.v1/feature.null.level-1/null-field) one of the following additional effects until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn):'
    - effect: |-
        - Gravitic Disruption: The first time on a [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) that a target takes damage, you can [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) them up to 2 squares.
        - Inertial Anchor: Any target who starts their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in the area can't [shift](scc.v1:mcdm.heroes.v1/movement/shifting).
        - Synaptic Break: Whenever you or any ally uses an ability against a target that has a [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) effect, the [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) is increased by 1.
    - effect: This ability remains active even after an encounter ends. It ends only if you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying) or if you willingly end it (no action required).
feature_type: ability
file_basename: null-field
file_dpath: feature/ability/null/level-1
flavor: You project an [aura](scc.v1:mcdm.heroes.v1/rule.combat/aura) that dampens the power of your foes.
item_id: null-field
item_name: Null Field
keywords:
    - Area
    - Psionic
level: "1"
name: Null Field
scc: mcdm.heroes.v1/feature.ability.null.level-1/null-field
source: mcdm.heroes.v1
target: Each enemy in the area
type: ability
---

```ds-feature
distance: 1 [aura](scc.v1:mcdm.heroes.v1/rule.combat/aura)
effects:
    - effect: Each target reduces their [potencies](scc.v1:mcdm.heroes.v1/rule.character/potency) by 1.
      name: Effect
    - effect: 'Once as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver) on each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn), you can spend 1 discipline and give your [Null Field](scc.v1:mcdm.heroes.v1/feature.null.level-1/null-field) one of the following additional effects until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn):'
    - effect: |-
        - Gravitic Disruption: The first time on a [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) that a target takes damage, you can [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) them up to 2 squares.
        - Inertial Anchor: Any target who starts their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in the area can't [shift](scc.v1:mcdm.heroes.v1/movement/shifting).
        - Synaptic Break: Whenever you or any ally uses an ability against a target that has a [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) effect, the [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) is increased by 1.
    - effect: This ability remains active even after an encounter ends. It ends only if you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying) or if you willingly end it (no action required).
feature_type: ability
flavor: You project an [aura](scc.v1:mcdm.heroes.v1/rule.combat/aura) that dampens the power of your foes.
keywords:
    - Area
    - Psionic
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: "null"
    distance: 1 [aura](scc.v1:mcdm.heroes.v1/rule.combat/aura)
    effects:
        - effect: Each target reduces their [potencies](scc.v1:mcdm.heroes.v1/rule.character/potency) by 1.
          name: Effect
        - effect: 'Once as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver) on each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn), you can spend 1 discipline and give your [Null Field](scc.v1:mcdm.heroes.v1/feature.null.level-1/null-field) one of the following additional effects until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn):'
        - effect: |-
            - Gravitic Disruption: The first time on a [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) that a target takes damage, you can [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) them up to 2 squares.
            - Inertial Anchor: Any target who starts their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in the area can't [shift](scc.v1:mcdm.heroes.v1/movement/shifting).
            - Synaptic Break: Whenever you or any ally uses an ability against a target that has a [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) effect, the [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) is increased by 1.
        - effect: This ability remains active even after an encounter ends. It ends only if you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying) or if you willingly end it (no action required).
    flavor: You project an [aura](scc.v1:mcdm.heroes.v1/rule.combat/aura) that dampens the power of your foes.
    keywords:
        - Area
        - Psionic
    level: "1"
    name: Null Field
    scc: mcdm.heroes.v1/feature.ability.null.level-1/null-field
    target: Each enemy in the area
    type: ability
name: Null Field
target: Each enemy in the area
type: feature
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
