---
action_type: Free maneuver
class: summoner
cost: 5 Essence
cost_amount: "5"
cost_resource: Essence
distance: Self
effects:
    - effect: 'Until the end of the encounter or until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), each [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) under your control during the encounter is the target of the following effect:'
      name: Effect
    - effect: The target's [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) can inflict I < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (EoT) to enemies. The [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) increases by 1 for each [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) that joined the [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike).
feature_source: summoner
feature_type: ability
file_basename: distraction-tactics
file_dpath: feature/ability/summoner/level-1
flavor: Your minions do the work to draw the heat away from your allies.
item_id: distraction-tactics
item_name: Distraction Tactics
keywords:
    - Magic
level: "1"
name: Distraction Tactics
scc: mcdm.summoner.v1/feature.ability.summoner.level-1/distraction-tactics
source: mcdm.summoner.v1
target: Special
type: ability
---

```ds-feature
cost: 5 Essence
distance: Self
effects:
    - effect: 'Until the end of the encounter or until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), each [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) under your control during the encounter is the target of the following effect:'
      name: Effect
    - effect: The target's [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) can inflict I < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (EoT) to enemies. The [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) increases by 1 for each [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) that joined the [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike).
feature_type: ability
flavor: Your minions do the work to draw the heat away from your allies.
keywords:
    - Magic
metadata:
    action_type: Free maneuver
    class: summoner
    cost: 5 Essence
    distance: Self
    effects:
        - effect: 'Until the end of the encounter or until you are [dying](scc.v1:mcdm.heroes.v1/rule.health/dying), each [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) under your control during the encounter is the target of the following effect:'
          name: Effect
        - effect: The target's [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) can inflict I < WEAK [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (EoT) to enemies. The [potency](scc.v1:mcdm.heroes.v1/rule.character/potency) increases by 1 for each [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) that joined the [strike](scc.v1:mcdm.heroes.v1/rule.combat/strike).
    feature_source: summoner
    flavor: Your minions do the work to draw the heat away from your allies.
    keywords:
        - Magic
    level: "1"
    name: Distraction Tactics
    scc: mcdm.summoner.v1/feature.ability.summoner.level-1/distraction-tactics
    target: Special
    type: ability
name: Distraction Tactics
target: Special
type: feature
usage: Free maneuver
```
