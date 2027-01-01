---
action_type: Triggered
class: summoner
cost: 3 Essence
distance: Summoner's Range
effects:
    - effect: If the target is a minion, they must be the only minion remaining in their squad.
      name: Special
    - effect: The [damage](../../../../rule/damage/damage.md) the target receives is reduced by an amount that leaves the target alive with 1 point of [Stamina](../../../../rule/health/stamina.md).
      name: Effect
feature_source: summoner
flavor: I command you to not die.
level: "1"
name: Not Yet!
scc: mcdm.summoner.v1/feature.ability.summoner.level-1/not-yet
target: One ally
trigger: The target receives enough damage to die or be destroyed.
type: ability
---

*I command you to not die.*

| **—** | **Triggered** |
|-------|-------------:|
| **📏 Summoner's Range** | **🎯 One ally** |

**Trigger:** The target receives enough damage to die or be destroyed.

**Special:** If the target is a minion, they must be the only minion remaining in their squad.

**Effect:** The [damage](../../../../rule/damage/damage.md) the target receives is reduced by an amount that leaves the target alive with 1 point of [Stamina](../../../../rule/health/stamina.md).
