---
action_type: Main action
class: summoner
cost: 5 Essence
distance: Melee 1
effects:
    - roll: Power Roll + Reason
      tier1: 5 + R corruption damage; 2 charges (see below)
      tier2: 8 + R corruption damage; 3 charges
      tier3: 11 + R corruption damage; 4 charges
    - effect: You can spend charges to activate one of the following effects. You can activate an effect multiple times. All charges disappear after using this ability.
      name: Effect
    - effect: |-
        - 1 charge: You or an ally within your Summoner's Range can spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
        - 1 charge: You or an ally within your Summoner's Range gain a [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge).
        - 2 charges: You call forth a signature [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) into an unoccupied space within your Summoner's Range.
feature_source: summoner
flavor: You pierce your foe and repurpose some of that 'fiber of their being' they weren't using.
keywords:
    - Magic
    - Melee
    - Strike
level: "1"
name: Essence Transfer
power_roll_characteristic: Reason
scc: mcdm.summoner.v1/feature.ability.summoner.level-1/essence-transfer
target: One creature
tier1: 5 + R corruption damage; 2 charges (see below)
tier2: 8 + R corruption damage; 3 charges
tier3: 11 + R corruption damage; 4 charges
type: ability
---

*You pierce your foe and repurpose some of that 'fiber of their being' they weren't using.*

| **Magic, Melee, Strike** | **Main action** |
|--------------------------|----------------:|
| **📏 Melee 1** | **🎯 One creature** |

**Power Roll + Reason:**

- **≤11:** 5 + R corruption damage; 2 charges (see below)
- **12-16:** 8 + R corruption damage; 3 charges
- **17+:** 11 + R corruption damage; 4 charges

**Effect:** You can spend charges to activate one of the following effects. You can activate an effect multiple times. All charges disappear after using this ability.

- 1 charge: You or an ally within your Summoner's Range can spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
- 1 charge: You or an ally within your Summoner's Range gain a [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge).
- 2 charges: You call forth a signature [minion](scc.v1:mcdm.summoner.v1/feature.summoner.level-1/minions) into an unoccupied space within your Summoner's Range.
