---
action_type: Main action
class: summoner
cost: 11 Essence
cost_amount: "11"
cost_resource: Essence
distance: Special
effects:
    - effect: Until the end of the encounter or you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), each square on the ground is considered teeming with minions. An enemy that ends their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in an affected square takes 5 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage). This [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) can't be reduced.
      name: Effect
    - effect: Additionally, you can use [Minion Bridge](scc.v1:mcdm.summoner.v1/feature.ability.summoner.level-1/minion-bridge) treating each affected square as an eligible minion (up to a maximum of 10 additional squares).
feature_source: summoner
feature_type: ability
file_basename: 10000-minions
file_dpath: feature/ability/summoner/level-9
flavor: The battle is now a war. Your entire army storms the field.
item_id: 10000-minions
item_name: 10,000 Minions
keywords:
    - Magic
level: "9"
name: 10,000 Minions
scc: mcdm.summoner.v1/feature.ability.summoner.level-9/10000-minions
source: mcdm.summoner.v1
target: Special
type: ability
---

```ds-feature
cost: 11 Essence
distance: Special
effects:
    - effect: Until the end of the encounter or you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), each square on the ground is considered teeming with minions. An enemy that ends their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in an affected square takes 5 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage). This [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) can't be reduced.
      name: Effect
    - effect: Additionally, you can use [Minion Bridge](scc.v1:mcdm.summoner.v1/feature.ability.summoner.level-1/minion-bridge) treating each affected square as an eligible minion (up to a maximum of 10 additional squares).
feature_type: ability
flavor: The battle is now a war. Your entire army storms the field.
keywords:
    - Magic
metadata:
    action_type: Main action
    class: summoner
    cost: 11 Essence
    distance: Special
    effects:
        - effect: Until the end of the encounter or you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), each square on the ground is considered teeming with minions. An enemy that ends their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in an affected square takes 5 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage). This [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) can't be reduced.
          name: Effect
        - effect: Additionally, you can use [Minion Bridge](scc.v1:mcdm.summoner.v1/feature.ability.summoner.level-1/minion-bridge) treating each affected square as an eligible minion (up to a maximum of 10 additional squares).
    feature_source: summoner
    flavor: The battle is now a war. Your entire army storms the field.
    keywords:
        - Magic
    level: "9"
    name: 10,000 Minions
    scc: mcdm.summoner.v1/feature.ability.summoner.level-9/10000-minions
    target: Special
    type: ability
name: 10,000 Minions
target: Special
type: feature
usage: Main action
```
