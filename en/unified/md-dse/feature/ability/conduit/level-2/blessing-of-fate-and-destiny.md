---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: conduit
cost: 5 Piety
cost_amount: "5"
cost_resource: Piety
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: 'You can target yourself instead of one creature with this ability. Choose one of the following effects, which lasts until the end of the encounter or until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying):'
      name: Effect
    - effect: |-
        - Whenever a target makes a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), they can roll three dice and choose which two rolls to use.
        - Whenever a target makes a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), they must roll three dice and use the lowest two rolls.
feature_type: ability
file_basename: blessing-of-fate-and-destiny
file_dpath: feature/ability/conduit/level-2
flavor: Your enemies suffer their fate; your allies embrace their destiny!
item_id: blessing-of-fate-and-destiny
item_name: Blessing of Fate and Destiny
keywords:
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
level: "2"
name: Blessing of Fate and Destiny
scc: mcdm.heroes.v1/feature.ability.conduit.level-2/blessing-of-fate-and-destiny
source: mcdm.heroes.v1
subclass: fate
target: Three creatures
type: ability
---

```ds-feature
cost: 5 Piety
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: 'You can target yourself instead of one creature with this ability. Choose one of the following effects, which lasts until the end of the encounter or until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying):'
      name: Effect
    - effect: |-
        - Whenever a target makes a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), they can roll three dice and choose which two rolls to use.
        - Whenever a target makes a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), they must roll three dice and use the lowest two rolls.
feature_type: ability
flavor: Your enemies suffer their fate; your allies embrace their destiny!
keywords:
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: conduit
    cost: 5 Piety
    distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
    effects:
        - effect: 'You can target yourself instead of one creature with this ability. Choose one of the following effects, which lasts until the end of the encounter or until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying):'
          name: Effect
        - effect: |-
            - Whenever a target makes a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), they can roll three dice and choose which two rolls to use.
            - Whenever a target makes a [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), they must roll three dice and use the lowest two rolls.
    flavor: Your enemies suffer their fate; your allies embrace their destiny!
    keywords:
        - Magic
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    level: "2"
    name: Blessing of Fate and Destiny
    scc: mcdm.heroes.v1/feature.ability.conduit.level-2/blessing-of-fate-and-destiny
    subclass: fate
    target: Three creatures
    type: ability
name: Blessing of Fate and Destiny
target: Three creatures
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
