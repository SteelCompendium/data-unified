---
action_type: Main action
class: summoner
cost: 11 Essence
cost_amount: "11"
cost_resource: Essence
distance: 4 burst
effects:
    - roll: Power Roll + [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason)
      tier1: 6 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4 M < WEAK push is vertical
      tier2: 10 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 5 M < AVERAGE push is vertical
      tier3: 14 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6 M < STRONG push is vertical
    - effect: You can use this ability as if in the space of one of your minions within your Summoner's Range.
      name: Effect
    - effect: You can change the [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) to be a type that your champion deals on their stat block (see [Portfolio Champion](scc.v1:mcdm.summoner.v1/feature.summoner.level-8/portfolio-champion)). For each enemy reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) by this ability, an ally within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) can move up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
feature_source: summoner
feature_type: ability
file_basename: the-champions-wrath
file_dpath: feature/ability/summoner/level-9
flavor: Your champion appears and goes into a rampage, clearing the way for your minions to march forth.
item_id: the-champions-wrath
item_name: The Champion's Wrath
keywords:
    - Area
    - Champion
    - Magic
    - Weapon
level: "9"
name: The Champion's Wrath
power_roll_characteristic: '[Reason](scc.v1:mcdm.heroes.v1/rule.character/reason)'
scc: mcdm.summoner.v1/feature.ability.summoner.level-9/the-champions-wrath
source: mcdm.summoner.v1
target: Each enemy in the area
tier1: 6 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4 M < WEAK push is vertical
tier2: 10 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 5 M < AVERAGE push is vertical
tier3: 14 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6 M < STRONG push is vertical
type: ability
---

```ds-feature
cost: 11 Essence
distance: 4 burst
effects:
    - roll: Power Roll + [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason)
      tier1: 6 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4 M < WEAK push is vertical
      tier2: 10 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 5 M < AVERAGE push is vertical
      tier3: 14 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6 M < STRONG push is vertical
    - effect: You can use this ability as if in the space of one of your minions within your Summoner's Range.
      name: Effect
    - effect: You can change the [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) to be a type that your champion deals on their stat block (see [Portfolio Champion](scc.v1:mcdm.summoner.v1/feature.summoner.level-8/portfolio-champion)). For each enemy reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) by this ability, an ally within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) can move up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
feature_type: ability
flavor: Your champion appears and goes into a rampage, clearing the way for your minions to march forth.
keywords:
    - Area
    - Champion
    - Magic
    - Weapon
metadata:
    action_type: Main action
    class: summoner
    cost: 11 Essence
    distance: 4 burst
    effects:
        - roll: Power Roll + [Reason](scc.v1:mcdm.heroes.v1/rule.character/reason)
          tier1: 6 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4 M < WEAK push is vertical
          tier2: 10 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 5 M < AVERAGE push is vertical
          tier3: 14 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6 M < STRONG push is vertical
        - effect: You can use this ability as if in the space of one of your minions within your Summoner's Range.
          name: Effect
        - effect: You can change the [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) to be a type that your champion deals on their stat block (see [Portfolio Champion](scc.v1:mcdm.summoner.v1/feature.summoner.level-8/portfolio-champion)). For each enemy reduced to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) by this ability, an ally within [distance](scc.v1:mcdm.heroes.v1/rule.combat/distance) can move up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed).
    feature_source: summoner
    flavor: Your champion appears and goes into a rampage, clearing the way for your minions to march forth.
    keywords:
        - Area
        - Champion
        - Magic
        - Weapon
    level: "9"
    name: The Champion's Wrath
    power_roll_characteristic: '[Reason](scc.v1:mcdm.heroes.v1/rule.character/reason)'
    scc: mcdm.summoner.v1/feature.ability.summoner.level-9/the-champions-wrath
    target: Each enemy in the area
    tier1: 6 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4 M < WEAK push is vertical
    tier2: 10 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 5 M < AVERAGE push is vertical
    tier3: 14 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage); [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) 6 M < STRONG push is vertical
    type: ability
name: The Champion's Wrath
target: Each enemy in the area
type: feature
usage: Main action
```
