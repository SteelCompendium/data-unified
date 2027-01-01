---
action_type: Main action
class: summoner
cost: 5 Essence
cost_amount: "5"
cost_resource: Essence
distance: Melee 3
effects:
    - roll: Power Roll + Reason
      tier1: R damage
      tier2: 2 + R damage
      tier3: 4 + R damage
    - effect: This [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike) deals an additional 2 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) for each ally [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to you.
      name: Effect
feature_source: summoner
feature_type: ability
file_basename: summoners-sword
file_dpath: feature/ability/summoner/level-1
flavor: You draw your strength from the army you surround yourself with and summon a hot blade of energy and fervor.
item_id: summoners-sword
item_name: Summoner's Sword
keywords:
    - Magic
    - Melee
    - Strike
level: "1"
name: Summoner's Sword
power_roll_characteristic: Reason
scc: mcdm.summoner.v1/feature.ability.summoner.level-1/summoners-sword
source: mcdm.summoner.v1
target: One creature or object
tier1: R damage
tier2: 2 + R damage
tier3: 4 + R damage
type: ability
---

```ds-feature
cost: 5 Essence
distance: Melee 3
effects:
    - roll: Power Roll + Reason
      tier1: R damage
      tier2: 2 + R damage
      tier3: 4 + R damage
    - effect: This [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike) deals an additional 2 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) for each ally [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to you.
      name: Effect
feature_type: ability
flavor: You draw your strength from the army you surround yourself with and summon a hot blade of energy and fervor.
keywords:
    - Magic
    - Melee
    - Strike
metadata:
    action_type: Main action
    class: summoner
    cost: 5 Essence
    distance: Melee 3
    effects:
        - roll: Power Roll + Reason
          tier1: R damage
          tier2: 2 + R damage
          tier3: 4 + R damage
        - effect: This [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike) deals an additional 2 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) for each ally [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to you.
          name: Effect
    feature_source: summoner
    flavor: You draw your strength from the army you surround yourself with and summon a hot blade of energy and fervor.
    keywords:
        - Magic
        - Melee
        - Strike
    level: "1"
    name: Summoner's Sword
    power_roll_characteristic: Reason
    scc: mcdm.summoner.v1/feature.ability.summoner.level-1/summoners-sword
    target: One creature or object
    tier1: R damage
    tier2: 2 + R damage
    tier3: 4 + R damage
    type: ability
name: Summoner's Sword
target: One creature or object
type: feature
usage: Main action
```
