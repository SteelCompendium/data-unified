---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 9 Ferocity
cost_amount: "9"
cost_resource: Ferocity
distance: Self
effects:
    - effect: 'Your companion transforms into a creature made of elemental energy. Choose a [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) from cold, fire, lightning, or sonic damage. While transformed, your companion gains the following benefits:'
      name: Effect
    - effect: |-
        - Your companion can [fly](scc.v1:mcdm.heroes.v1/movement/fly). If they could already [fly](scc.v1:mcdm.heroes.v1/movement/fly), they gain a +2 [bonus](scc.v1:mcdm.heroes.v1/rule.dice/bonuses-and-penalties) to [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
        - When your companion enters another creature's space for the first time on a [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) or damages a creature with a [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), your companion deals 5 damage of the chosen type to the creature.
        - Your companion has immunity all to the chosen [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) and immunity 5 to all other damage.
    - effect: Your companion's transformation lasts until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn). At the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn), you can spend 3 ferocity to extend the transformation's duration for one [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn). When you do so, you can change the chosen [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type).
    - cost: Spend 2 Ferocity
      effect: You also transform.
feature_type: ability
file_basename: elements-unleashed
file_dpath: feature/ability/beastheart/level-6
flavor: Your companion's body becomes a bank of glowing coals, a web of arcing lightning, a cloud of rumbling thunder, or a flurry of dancing ice crystals.
item_id: elements-unleashed
item_name: Elements Unleashed
keywords:
    - Companion
    - Magic
level: "6"
name: Elements Unleashed
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-6/elements-unleashed
source: mcdm.beastheart.v1
subclass: spark
target: Self
type: ability
---

```ds-feature
cost: 9 Ferocity
distance: Self
effects:
    - effect: 'Your companion transforms into a creature made of elemental energy. Choose a [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) from cold, fire, lightning, or sonic damage. While transformed, your companion gains the following benefits:'
      name: Effect
    - effect: |-
        - Your companion can [fly](scc.v1:mcdm.heroes.v1/movement/fly). If they could already [fly](scc.v1:mcdm.heroes.v1/movement/fly), they gain a +2 [bonus](scc.v1:mcdm.heroes.v1/rule.dice/bonuses-and-penalties) to [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
        - When your companion enters another creature's space for the first time on a [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) or damages a creature with a [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), your companion deals 5 damage of the chosen type to the creature.
        - Your companion has immunity all to the chosen [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) and immunity 5 to all other damage.
    - effect: Your companion's transformation lasts until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn). At the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn), you can spend 3 ferocity to extend the transformation's duration for one [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn). When you do so, you can change the chosen [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type).
    - cost: Spend 2 Ferocity
      effect: You also transform.
feature_type: ability
flavor: Your companion's body becomes a bank of glowing coals, a web of arcing lightning, a cloud of rumbling thunder, or a flurry of dancing ice crystals.
keywords:
    - Companion
    - Magic
metadata:
    action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 9 Ferocity
    distance: Self
    effects:
        - effect: 'Your companion transforms into a creature made of elemental energy. Choose a [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) from cold, fire, lightning, or sonic damage. While transformed, your companion gains the following benefits:'
          name: Effect
        - effect: |-
            - Your companion can [fly](scc.v1:mcdm.heroes.v1/movement/fly). If they could already [fly](scc.v1:mcdm.heroes.v1/movement/fly), they gain a +2 [bonus](scc.v1:mcdm.heroes.v1/rule.dice/bonuses-and-penalties) to [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
            - When your companion enters another creature's space for the first time on a [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) or damages a creature with a [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), your companion deals 5 damage of the chosen type to the creature.
            - Your companion has immunity all to the chosen [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) and immunity 5 to all other damage.
        - effect: Your companion's transformation lasts until the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn). At the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn), you can spend 3 ferocity to extend the transformation's duration for one [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn). When you do so, you can change the chosen [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type).
        - cost: Spend 2 Ferocity
          effect: You also transform.
    flavor: Your companion's body becomes a bank of glowing coals, a web of arcing lightning, a cloud of rumbling thunder, or a flurry of dancing ice crystals.
    keywords:
        - Companion
        - Magic
    level: "6"
    name: Elements Unleashed
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-6/elements-unleashed
    subclass: spark
    target: Self
    type: ability
name: Elements Unleashed
target: Self
type: feature
usage: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
