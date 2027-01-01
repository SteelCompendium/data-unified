---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 11 Ferocity
cost_amount: "11"
cost_resource: Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: You, your companion, and the target enter the heart of an eternal storm on Quintessence. The three of you can't affect or be affected by any creatures except each other. Creatures in this area are always [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to each other and can't move or [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) away from each other, but can otherwise act normally.
      name: Effect
    - effect: While on Quintessence, the target takes 5 cold damage, 5 fire damage, 5 lightning damage, and 5 sonic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
    - effect: The effect ends when one of you dies or you end it as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver). The target can make a [save](scc.v1:mcdm.heroes.v1/rule.general/saving-throw) at the end of each of their [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn) to end the effect early. When the effect ends, you each reappear in the space you left or the nearest unoccupied space. If the target dies on Quintessence, their remains do not return.
feature_type: ability
file_basename: lets-take-this-outside
file_dpath: feature/ability/beastheart/level-9
flavor: Your companion drags your chosen foe into storms of the Primordial Plane.
item_id: lets-take-this-outside
item_name: Let's Take This Outside
keywords:
    - Companion
    - Magic
level: "9"
name: Let's Take This Outside
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/lets-take-this-outside
source: mcdm.beastheart.v1
subclass: prowler
target: One creature
type: ability
---

```ds-feature
cost: 11 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: You, your companion, and the target enter the heart of an eternal storm on Quintessence. The three of you can't affect or be affected by any creatures except each other. Creatures in this area are always [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to each other and can't move or [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) away from each other, but can otherwise act normally.
      name: Effect
    - effect: While on Quintessence, the target takes 5 cold damage, 5 fire damage, 5 lightning damage, and 5 sonic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
    - effect: The effect ends when one of you dies or you end it as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver). The target can make a [save](scc.v1:mcdm.heroes.v1/rule.general/saving-throw) at the end of each of their [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn) to end the effect early. When the effect ends, you each reappear in the space you left or the nearest unoccupied space. If the target dies on Quintessence, their remains do not return.
feature_type: ability
flavor: Your companion drags your chosen foe into storms of the Primordial Plane.
keywords:
    - Companion
    - Magic
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    cost: 11 Ferocity
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
    effects:
        - effect: You, your companion, and the target enter the heart of an eternal storm on Quintessence. The three of you can't affect or be affected by any creatures except each other. Creatures in this area are always [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to each other and can't move or [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) away from each other, but can otherwise act normally.
          name: Effect
        - effect: While on Quintessence, the target takes 5 cold damage, 5 fire damage, 5 lightning damage, and 5 sonic damage at the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn).
        - effect: The effect ends when one of you dies or you end it as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver). The target can make a [save](scc.v1:mcdm.heroes.v1/rule.general/saving-throw) at the end of each of their [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn) to end the effect early. When the effect ends, you each reappear in the space you left or the nearest unoccupied space. If the target dies on Quintessence, their remains do not return.
    flavor: Your companion drags your chosen foe into storms of the Primordial Plane.
    keywords:
        - Companion
        - Magic
    level: "9"
    name: Let's Take This Outside
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/lets-take-this-outside
    subclass: prowler
    target: One creature
    type: ability
name: Let's Take This Outside
target: One creature
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
