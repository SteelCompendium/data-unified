---
class: beastheart
effects:
    - effect: Your [wild nature](wild-nature.md) grants you a maneuver, as shown on the Wild Nature Maneuvers table. Each maneuver can be used only by the [beastheart](../../../class/beastheart.md).
    - effect: |-
        | Wild Nature | Maneuver                                                                                         |
        |-------------|--------------------------------------------------------------------------------------------------|
        | Guardian    | [Living Arrow](../../ability/beastheart/level-1/living-arrow.md)           |
        | Prowler     | [Lightning Leap](../../ability/beastheart/level-1/lightning-leap.md)       |
        | Punisher    | [Avalanche Rush](../../ability/beastheart/level-1/avalanche-rush.md)       |
        | Spark       | [Jaws of the Storm](../../ability/beastheart/level-1/jaws-of-the-storm.md) |
level: "1"
name: Wild Nature Maneuver
scc: mcdm.beastheart.v1/feature.beastheart.level-1/wild-nature-maneuver
type: feature
---

Your [wild nature](wild-nature.md) grants you a maneuver, as shown on the Wild Nature Maneuvers table. Each maneuver can be used only by the [beastheart](../../../class/beastheart.md).

| Wild Nature | Maneuver                                                                                         |
|-------------|--------------------------------------------------------------------------------------------------|
| Guardian    | [Living Arrow](../../ability/beastheart/level-1/living-arrow.md)           |
| Prowler     | [Lightning Leap](../../ability/beastheart/level-1/lightning-leap.md)       |
| Punisher    | [Avalanche Rush](../../ability/beastheart/level-1/avalanche-rush.md)       |
| Spark       | [Jaws of the Storm](../../ability/beastheart/level-1/jaws-of-the-storm.md) |

### Avalanche Rush {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/avalanche-rush" data-subclass="punisher"}

*You ride a cascade of ice over your foes.*

| **Beastheart, [Melee](../../../rule/combat/melee.md), Weapon** |        **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                | **🎯 One creature** |

**Effect:** The target takes damage equal to 3 + your [Might](../../../rule/character/might.md) score, and if they have M < AVERAGE, they are knocked [prone](../../../condition/prone.md).

You can move up to 3 squares before and after you use this ability. During this movement, a [prone](../../../condition/prone.md) enemy's space doesn't count as [difficult terrain](../../../movement/difficult-terrain.md), and the first time you enter a [prone](../../../condition/prone.md) enemy's space, that enemy takes cold damage equal to your [Might](../../../rule/character/might.md) score.

**Spend 1 Ferocity:** If the target has M < STRONG, they are knocked [prone](../../../condition/prone.md).

### Jaws of the Storm {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/jaws-of-the-storm" data-subclass="spark"}

*Your foes are torn by a tempest of primordial teeth and claws.*

| **Area, Beastheart, Magic** |                  **[Maneuver](../../../rule/combat/turn.md)** |
|-----------------------------|------------------------------:|
| **📏 2 [cube](../../../rule/combat/cube.md) within 5**      | **🎯 Each enemy in the area** |

**Effect:** Each target takes cold, fire, lightning, or sonic damage (your choice) equal to your [Might](../../../rule/character/might.md) score.

**Spend 1 Ferocity:** The size of the [cube](../../../rule/combat/cube.md) increases by 1.

### Lightning Leap {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/lightning-leap" data-subclass="prowler"}

*You summon a lightning bolt and ride it into battle.*

| **Beastheart, [Melee](../../../rule/combat/melee.md), Weapon** |        **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                | **🎯 One creature** |

**Effect:** The target takes damage equal to 3 + your [Might](../../../rule/character/might.md) score. Before you use this ability, you can [jump](../../../movement/jump.md) up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score in a straight line. During this jump, enemies' spaces don't count as [difficult terrain](../../../movement/difficult-terrain.md) for you. The target takes extra lightning damage equal to the number of squares you jumped this way.

**Spend 1 Ferocity:** Your jump doesn't provoke [opportunity attacks](../../../rule/combat/opportunity-attack.md).

### Living Arrow {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-1/living-arrow" data-subclass="guardian"}

*You point, and your companion appears.*

| **Beastheart, Magic, [Ranged](../../../rule/combat/ranged.md)** |                **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------------------|----------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**              | **🎯 One unoccupied space** |

**Effect:** If your companion is within range and can fit into the target space, they [teleport](../../../movement/teleport.md) to the space. They can then make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md).

**Spend 1 Ferocity:** The [distance](../../../rule/combat/distance.md) increases to [ranged](../../../rule/combat/ranged.md) 15.
