---
action_type: Main action
class: summoner
cost: 5 Essence
cost_amount: "5"
cost_resource: Essence
distance: Summoner's Range
effects:
    - roll: Power Roll + Reason
      tier1: You summon four [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
      tier2: You summon five [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
      tier3: You summon six [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
    - effect: The [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) are summoned within distance regardless of your minion maximum and without organizing them into squads. Each newly summoned [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) immediately moves up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed) toward a creature or object.
      name: Effect
    - effect: If they move adjacent to their target, become targeted by an [opportunity attack](scc.v1:mcdm.heroes.v1/rule.combat/opportunity-attack), or stop moving, they explode, dealing 2 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) to one adjacent creature or object and pushing them 1 square. If a target is affected by two or more minions' explosions, the effects stack. These [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) activate no effects upon death, and you gain no [essence](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/essence) from their deaths.
    - effect: In addition to the [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) summoned as a part of this ability, you can choose to command any number of your [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) within distance, provided they haven't used a main action or maneuver during the [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
      name: Special
feature_source: summoner
feature_type: ability
file_basename: explosive-parade
file_dpath: feature/ability/summoner/level-1
flavor: Your minions swell with energy until they can no longer exist in this realm.
item_id: explosive-parade
item_name: Explosive Parade
keywords:
    - Magic
    - Ranged
level: "1"
name: Explosive Parade
power_roll_characteristic: Reason
scc: mcdm.summoner.v1/feature.ability.summoner.level-1/explosive-parade
source: mcdm.summoner.v1
target: Special
tier1: You summon four [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
tier2: You summon five [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
tier3: You summon six [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
type: ability
---

```ds-feature
cost: 5 Essence
distance: Summoner's Range
effects:
    - roll: Power Roll + Reason
      tier1: You summon four [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
      tier2: You summon five [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
      tier3: You summon six [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
    - effect: The [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) are summoned within distance regardless of your minion maximum and without organizing them into squads. Each newly summoned [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) immediately moves up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed) toward a creature or object.
      name: Effect
    - effect: If they move adjacent to their target, become targeted by an [opportunity attack](scc.v1:mcdm.heroes.v1/rule.combat/opportunity-attack), or stop moving, they explode, dealing 2 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) to one adjacent creature or object and pushing them 1 square. If a target is affected by two or more minions' explosions, the effects stack. These [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) activate no effects upon death, and you gain no [essence](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/essence) from their deaths.
    - effect: In addition to the [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) summoned as a part of this ability, you can choose to command any number of your [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) within distance, provided they haven't used a main action or maneuver during the [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
      name: Special
feature_type: ability
flavor: Your minions swell with energy until they can no longer exist in this realm.
keywords:
    - Magic
    - Ranged
metadata:
    action_type: Main action
    class: summoner
    cost: 5 Essence
    distance: Summoner's Range
    effects:
        - roll: Power Roll + Reason
          tier1: You summon four [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
          tier2: You summon five [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
          tier3: You summon six [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
        - effect: The [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) are summoned within distance regardless of your minion maximum and without organizing them into squads. Each newly summoned [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) immediately moves up to their [speed](scc.v1:mcdm.heroes.v1/rule.character/speed) toward a creature or object.
          name: Effect
        - effect: If they move adjacent to their target, become targeted by an [opportunity attack](scc.v1:mcdm.heroes.v1/rule.combat/opportunity-attack), or stop moving, they explode, dealing 2 [damage](scc.v1:mcdm.heroes.v1/rule.damage/damage) to one adjacent creature or object and pushing them 1 square. If a target is affected by two or more minions' explosions, the effects stack. These [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) activate no effects upon death, and you gain no [essence](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/essence) from their deaths.
        - effect: In addition to the [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) summoned as a part of this ability, you can choose to command any number of your [minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) within distance, provided they haven't used a main action or maneuver during the [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
          name: Special
    feature_source: summoner
    flavor: Your minions swell with energy until they can no longer exist in this realm.
    keywords:
        - Magic
        - Ranged
    level: "1"
    name: Explosive Parade
    power_roll_characteristic: Reason
    scc: mcdm.summoner.v1/feature.ability.summoner.level-1/explosive-parade
    target: Special
    tier1: You summon four [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
    tier2: You summon five [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
    tier3: You summon six [signature minions](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions).
    type: ability
name: Explosive Parade
target: Special
type: feature
usage: Main action
```
