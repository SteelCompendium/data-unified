---
class: beastheart
effects:
    - effect: You and your companion share a primordial bond so intense your hearts literally beat as one. If your partner is lost, you can split your heart in two and summon them back to your side.
    - effect: Both you and your companion can use the following ability.
level: "1"
name: Heart of the Beast
scc: mcdm.beastheart.v1/feature.beastheart.level-1/heart-of-the-beast
type: feature
---

You and your companion share a primordial bond so intense your hearts literally beat as one. If your partner is lost, you can split your heart in two and summon them back to your side.

Both you and your companion can use the following ability.

### Heart of the Beast {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/heart-of-the-beast"}

*"Better look away—this might not be pretty."*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------|-------------:|
| **📏 Self**       | **🎯 Self**  |

**Effect:** You must spend a [Recovery](../../../rule/health/recoveries.md) without regaining [Stamina](../../../rule/health/stamina.md). Your partner gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to your [recovery value](../../../rule/health/recoveries.md) as they leap out of your chest. Your partner [teleports](../../../movement/teleport.md) to your space from any distance, even if they don't have [line of effect](../../../rule/combat/line-of-effect.md) to you.

**Spend 1 Ferocity:** Your partner can [shift](../../../movement/shifting.md) up to their [speed](../../../rule/character/speed.md).

**Spend 1–5 Ferocity:** Your partner gains additional [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to their [Might](../../../rule/character/might.md) score for each ferocity spent this way.

**Spend 5 Ferocity:** You restore your dead partner to life with 1 [Stamina](../../../rule/health/stamina.md), even if their body was destroyed. They gain no [temporary Stamina](../../../rule/health/temporary-stamina.md) if you use this ability this way.

### Feral Strike {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/feral-strike" data-subtype="signature"}

Relying on their instincts, your companion launches toward the nearest threat. Your companion lunges into the fray, attacking wildly with teeth, claws, or other weapons.

| **Area, Companion, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |                  **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------------------|---------------------------------:|
| **📏 1 [burst](../../../rule/combat/burst.md)**                             | **🎯 Each creature in the area** |

**Effect:** Your companion moves up to a number of squares equal to their [Intuition](../../../rule/character/intuition.md) score straight toward the closest enemy they are aware of, avoiding [damaging terrain](../../../movement/damaging-terrain.md) and ending the movement when they are [adjacent](../../../rule/combat/adjacent.md) to that enemy.

Your companion then makes the following [power roll](../../../rule/dice/power-roll.md):

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 1 + M damage
- **12-16:** 3 + M damage
- **17+:** 4 + M damage

This ability gains the following benefit based on your [wild nature](wild-nature.md).

- **Guardian:** Each enemy target is [taunted](../../../condition/taunted.md) by your companion until the start of your next [turn](../../../rule/combat/turn.md).
- **Prowler:** Each enemy target is [weakened](../../../condition/weakened.md) until the start of your next [turn](../../../rule/combat/turn.md).
- **Punisher:** Your companion [slides](../../../movement/forced-movement.md) each target up to a number of squares equal to their [Might](../../../rule/character/might.md) score.
- **Spark:** This [strike](../../../rule/combat/strike.md) deals cold, fire, lightning, or sonic damage. You gain 1 [surge](../../../rule/resource/surge.md).
