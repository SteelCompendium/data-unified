---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
distance: 1 [burst](../../../../rule/combat/burst.md)
effects:
    - effect: Relying on their instincts, your companion launches toward the nearest threat. Your companion lunges into the fray, attacking wildly with teeth, claws, or other weapons.
    - effect: Your companion moves up to a number of squares equal to their [Intuition](../../../../rule/character/intuition.md) score straight toward the closest enemy they are aware of, avoiding [damaging terrain](../../../../movement/damaging-terrain.md) and ending the movement when they are [adjacent](../../../../rule/combat/adjacent.md) to that enemy.
      name: Effect
    - effect: 'Your companion then makes the following [power roll](../../../../rule/dice/power-roll.md):'
      roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 1 + M damage
      tier2: 3 + M damage
      tier3: 4 + M damage
    - effect: This ability gains the following benefit based on your [wild nature](../../../beastheart/level-1/wild-nature.md).
    - effect: |-
        - **Guardian:** Each enemy target is [taunted](../../../../condition/taunted.md) by your companion until the start of your next [turn](../../../../rule/combat/turn.md).
        - **Prowler:** Each enemy target is [weakened](../../../../condition/weakened.md) until the start of your next [turn](../../../../rule/combat/turn.md).
        - **Punisher:** Your companion [slides](../../../../movement/forced-movement.md) each target up to a number of squares equal to their [Might](../../../../rule/character/might.md) score.
        - **Spark:** This [strike](../../../../rule/combat/strike.md) deals cold, fire, lightning, or sonic damage. You gain 1 [surge](../../../../rule/resource/surge.md).
feature_type: ability
file_basename: feral-strike
file_dpath: feature/ability/beastheart/level-1
item_id: feral-strike
item_name: Feral Strike
keywords:
    - Area
    - Companion
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
level: "1"
name: Feral Strike
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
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
distance: 1 [burst](../../../../rule/combat/burst.md)
effects:
    - effect: Relying on their instincts, your companion launches toward the nearest threat. Your companion lunges into the fray, attacking wildly with teeth, claws, or other weapons.
    - effect: Your companion moves up to a number of squares equal to their [Intuition](../../../../rule/character/intuition.md) score straight toward the closest enemy they are aware of, avoiding [damaging terrain](../../../../movement/damaging-terrain.md) and ending the movement when they are [adjacent](../../../../rule/combat/adjacent.md) to that enemy.
      name: Effect
    - effect: 'Your companion then makes the following [power roll](../../../../rule/dice/power-roll.md):'
      roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 1 + M damage
      tier2: 3 + M damage
      tier3: 4 + M damage
    - effect: This ability gains the following benefit based on your [wild nature](../../../beastheart/level-1/wild-nature.md).
    - effect: |-
        - **Guardian:** Each enemy target is [taunted](../../../../condition/taunted.md) by your companion until the start of your next [turn](../../../../rule/combat/turn.md).
        - **Prowler:** Each enemy target is [weakened](../../../../condition/weakened.md) until the start of your next [turn](../../../../rule/combat/turn.md).
        - **Punisher:** Your companion [slides](../../../../movement/forced-movement.md) each target up to a number of squares equal to their [Might](../../../../rule/character/might.md) score.
        - **Spark:** This [strike](../../../../rule/combat/strike.md) deals cold, fire, lightning, or sonic damage. You gain 1 [surge](../../../../rule/resource/surge.md).
feature_type: ability
keywords:
    - Area
    - Companion
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
metadata:
    action_type: '[Main action](../../../../rule/combat/turn.md)'
    class: beastheart
    distance: 1 [burst](../../../../rule/combat/burst.md)
    effects:
        - effect: Relying on their instincts, your companion launches toward the nearest threat. Your companion lunges into the fray, attacking wildly with teeth, claws, or other weapons.
        - effect: Your companion moves up to a number of squares equal to their [Intuition](../../../../rule/character/intuition.md) score straight toward the closest enemy they are aware of, avoiding [damaging terrain](../../../../movement/damaging-terrain.md) and ending the movement when they are [adjacent](../../../../rule/combat/adjacent.md) to that enemy.
          name: Effect
        - effect: 'Your companion then makes the following [power roll](../../../../rule/dice/power-roll.md):'
          roll: Power Roll + [Might](../../../../rule/character/might.md)
          tier1: 1 + M damage
          tier2: 3 + M damage
          tier3: 4 + M damage
        - effect: This ability gains the following benefit based on your [wild nature](../../../beastheart/level-1/wild-nature.md).
        - effect: |-
            - **Guardian:** Each enemy target is [taunted](../../../../condition/taunted.md) by your companion until the start of your next [turn](../../../../rule/combat/turn.md).
            - **Prowler:** Each enemy target is [weakened](../../../../condition/weakened.md) until the start of your next [turn](../../../../rule/combat/turn.md).
            - **Punisher:** Your companion [slides](../../../../movement/forced-movement.md) each target up to a number of squares equal to their [Might](../../../../rule/character/might.md) score.
            - **Spark:** This [strike](../../../../rule/combat/strike.md) deals cold, fire, lightning, or sonic damage. You gain 1 [surge](../../../../rule/resource/surge.md).
    keywords:
        - Area
        - Companion
        - '[Melee](../../../../rule/combat/melee.md)'
        - '[Strike](../../../../rule/combat/strike.md)'
        - Weapon
    level: "1"
    name: Feral Strike
    power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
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
usage: '[Main action](../../../../rule/combat/turn.md)'
```
