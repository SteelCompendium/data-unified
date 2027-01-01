---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
cost_amount: "11"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage
      tier2: 15 + M damage
      tier3: 25 + M damage
    - effect: Your companion can use this ability against an [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) target, making their own [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll). Both [power rolls](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) if either of you is [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding), [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), or [winded](scc.v1:mcdm.heroes.v1/rule.health/winded), and your [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) has a double [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) if your companion is dead or otherwise unable to act.
      name: Effect
feature_type: ability
file_basename: on-the-razors-edge
file_dpath: feature/ability/beastheart/level-8
flavor: Driven by the pain and desperation of battle, you and your companion spend your last strength in a flurry of wild attacks.
item_id: on-the-razors-edge
item_name: On the Razor's Edge
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "8"
name: On the Razor's Edge
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-8/on-the-razors-edge
source: mcdm.beastheart.v1
target: One creature or object
tier1: 5 + M damage
tier2: 15 + M damage
tier3: 25 + M damage
type: ability
---

```ds-feature
cost: 11 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage
      tier2: 15 + M damage
      tier3: 25 + M damage
    - effect: Your companion can use this ability against an [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) target, making their own [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll). Both [power rolls](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) if either of you is [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding), [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), or [winded](scc.v1:mcdm.heroes.v1/rule.health/winded), and your [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) has a double [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) if your companion is dead or otherwise unable to act.
      name: Effect
feature_type: ability
flavor: Driven by the pain and desperation of battle, you and your companion spend your last strength in a flurry of wild attacks.
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 11 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 5 + M damage
          tier2: 15 + M damage
          tier3: 25 + M damage
        - effect: Your companion can use this ability against an [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) target, making their own [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll). Both [power rolls](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) if either of you is [bleeding](scc.v1:mcdm.heroes.v1/condition/bleeding), [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), or [winded](scc.v1:mcdm.heroes.v1/rule.health/winded), and your [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) has a double [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge) if your companion is dead or otherwise unable to act.
          name: Effect
    flavor: Driven by the pain and desperation of battle, you and your companion spend your last strength in a flurry of wild attacks.
    keywords:
        - Beastheart
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "8"
    name: On the Razor's Edge
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-8/on-the-razors-edge
    target: One creature or object
    tier1: 5 + M damage
    tier2: 15 + M damage
    tier3: 25 + M damage
    type: ability
name: On the Razor's Edge
target: One creature or object
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
