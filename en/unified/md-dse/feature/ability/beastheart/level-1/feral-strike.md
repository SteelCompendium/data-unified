---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: 1 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - effect: Relying on their instincts, your companion launches toward the nearest threat. Your companion lunges into the fray, attacking wildly with teeth, claws, or other weapons.
    - effect: Your companion moves up to a number of squares equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score straight toward the closest enemy they are aware of, avoiding [damaging terrain](scc.v1:mcdm.heroes.v1/movement/damaging-terrain) and ending the movement when they are [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to that enemy.
      name: Effect
    - effect: 'Your companion then makes the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll):'
      roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 1 + M damage
      tier2: 3 + M damage
      tier3: 4 + M damage
    - effect: This ability gains the following benefit based on your [wild nature](scc.v1:mcdm.beastheart.v1/feature.beastheart.level-1/wild-nature).
    - effect: |-
        - **Guardian:** Each enemy target is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) by your companion until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
        - **Prowler:** Each enemy target is [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
        - **Punisher:** Your companion [slides](scc.v1:mcdm.heroes.v1/movement/forced-movement) each target up to a number of squares equal to their [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
        - **Spark:** This [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike) deals cold, fire, lightning, or sonic damage. You gain 1 [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge).
feature_type: ability
file_basename: feral-strike
file_dpath: feature/ability/beastheart/level-1
item_id: feral-strike
item_name: Feral Strike
keywords:
    - Area
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "1"
name: Feral Strike
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/feral-strike
source: mcdm.beastheart.v1
subtype: signature
target: Each creature in the area
tier1: 1 + M damage
tier2: 3 + M damage
tier3: 4 + M damage
type: ability
---

```ds-feature
distance: 1 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
effects:
    - effect: Relying on their instincts, your companion launches toward the nearest threat. Your companion lunges into the fray, attacking wildly with teeth, claws, or other weapons.
    - effect: Your companion moves up to a number of squares equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score straight toward the closest enemy they are aware of, avoiding [damaging terrain](scc.v1:mcdm.heroes.v1/movement/damaging-terrain) and ending the movement when they are [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to that enemy.
      name: Effect
    - effect: 'Your companion then makes the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll):'
      roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 1 + M damage
      tier2: 3 + M damage
      tier3: 4 + M damage
    - effect: This ability gains the following benefit based on your [wild nature](scc.v1:mcdm.beastheart.v1/feature.beastheart.level-1/wild-nature).
    - effect: |-
        - **Guardian:** Each enemy target is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) by your companion until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
        - **Prowler:** Each enemy target is [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
        - **Punisher:** Your companion [slides](scc.v1:mcdm.heroes.v1/movement/forced-movement) each target up to a number of squares equal to their [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
        - **Spark:** This [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike) deals cold, fire, lightning, or sonic damage. You gain 1 [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge).
feature_type: ability
keywords:
    - Area
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    distance: 1 [burst](scc.v1:mcdm.heroes.v1/rule.combat/burst)
    effects:
        - effect: Relying on their instincts, your companion launches toward the nearest threat. Your companion lunges into the fray, attacking wildly with teeth, claws, or other weapons.
        - effect: Your companion moves up to a number of squares equal to their [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition) score straight toward the closest enemy they are aware of, avoiding [damaging terrain](scc.v1:mcdm.heroes.v1/movement/damaging-terrain) and ending the movement when they are [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to that enemy.
          name: Effect
        - effect: 'Your companion then makes the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll):'
          roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 1 + M damage
          tier2: 3 + M damage
          tier3: 4 + M damage
        - effect: This ability gains the following benefit based on your [wild nature](scc.v1:mcdm.beastheart.v1/feature.beastheart.level-1/wild-nature).
        - effect: |-
            - **Guardian:** Each enemy target is [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) by your companion until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
            - **Prowler:** Each enemy target is [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
            - **Punisher:** Your companion [slides](scc.v1:mcdm.heroes.v1/movement/forced-movement) each target up to a number of squares equal to their [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score.
            - **Spark:** This [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike) deals cold, fire, lightning, or sonic damage. You gain 1 [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge).
    keywords:
        - Area
        - Companion
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "1"
    name: Feral Strike
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/feral-strike
    subtype: signature
    target: Each creature in the area
    tier1: 1 + M damage
    tier2: 3 + M damage
    tier3: 4 + M damage
    type: ability
name: Feral Strike
target: Each creature in the area
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
