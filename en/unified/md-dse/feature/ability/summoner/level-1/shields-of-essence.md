---
action_type: Maneuver
class: summoner
cost: 5 Essence
cost_amount: "5"
cost_resource: Essence
distance: Summoner's Range
effects:
    - roll: Power Roll + Reason
      tier1: Three creatures
      tier2: Four creatures
      tier3: Five creatures
    - effect: Until the end of the encounter, each target can use a [free triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) whenever they take [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) to reduce the incoming [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) by half and then lose this effect.
      name: Effect
feature_source: summoner
feature_type: ability
file_basename: shields-of-essence
file_dpath: feature/ability/summoner/level-1
flavor: You call forth protective forces to keep you all from harm.
item_id: shields-of-essence
item_name: Shields of Essence
keywords:
    - Magic
    - Ranged
level: "1"
name: Shields of Essence
power_roll_characteristic: Reason
scc: mcdm.summoner.v1/feature.ability.summoner.level-1/shields-of-essence
source: mcdm.summoner.v1
target: Special
tier1: Three creatures
tier2: Four creatures
tier3: Five creatures
type: ability
---

```ds-feature
cost: 5 Essence
distance: Summoner's Range
effects:
    - roll: Power Roll + Reason
      tier1: Three creatures
      tier2: Four creatures
      tier3: Five creatures
    - effect: Until the end of the encounter, each target can use a [free triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) whenever they take [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) to reduce the incoming [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) by half and then lose this effect.
      name: Effect
feature_type: ability
flavor: You call forth protective forces to keep you all from harm.
keywords:
    - Magic
    - Ranged
metadata:
    action_type: Maneuver
    class: summoner
    cost: 5 Essence
    distance: Summoner's Range
    effects:
        - roll: Power Roll + Reason
          tier1: Three creatures
          tier2: Four creatures
          tier3: Five creatures
        - effect: Until the end of the encounter, each target can use a [free triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) whenever they take [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) to reduce the incoming [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) by half and then lose this effect.
          name: Effect
    feature_source: summoner
    flavor: You call forth protective forces to keep you all from harm.
    keywords:
        - Magic
        - Ranged
    level: "1"
    name: Shields of Essence
    power_roll_characteristic: Reason
    scc: mcdm.summoner.v1/feature.ability.summoner.level-1/shields-of-essence
    target: Special
    tier1: Three creatures
    tier2: Four creatures
    tier3: Five creatures
    type: ability
name: Shields of Essence
target: Special
type: feature
usage: Maneuver
```
