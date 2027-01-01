---
class: talent
effects:
    - effect: Your [talent tradition](../level-1/talent-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 9th-Level Chronopathy Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Telekinesis Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Telepathy Abilities

        Choose one of the following abilities.
level: "9"
name: 9th-Level Tradition Ability
scc: mcdm.heroes.v1/feature.talent.level-9/9th-level-tradition-ability
type: feature
---

Your [talent tradition](../level-1/talent-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 9th-Level Chronopathy Abilities

Choose one of the following abilities.

### Acceleration Field {data-scc="mcdm.heroes.v1/feature.ability.talent.level-9/acceleration-field" data-cost="11 Clarity" data-subclass="chronopathy"}


*You forcibly stuff more moments into a critical point in time, knowing full well you might need to steal some of your own.*

| **Chronopathy, Psionic, [Ranged](../../../rule/combat/ranged.md)** |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 5**                  | **🎯 Three allies** |

**Effect:** Each target can use any main action available to them as a free [triggered action](../../../rule/combat/triggered-action.md), but they lose their main action on their next [turn](../../../rule/combat/turn.md).

**Strained:** Make a [power roll](../../../rule/dice/power-roll.md) that targets you and each enemy within [distance](../../../rule/combat/distance.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 4 corruption damage; [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 6 corruption damage; [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 10 corruption damage; [slowed](../../../condition/slowed.md) (save ends)

### Borrow From the Future {data-scc="mcdm.heroes.v1/feature.ability.talent.level-9/borrow-from-the-future" data-cost="11 Clarity" data-subclass="chronopathy"}


*You lean on future heroism to assist you in the now.*

| **Area, Chronopathy, Psionic** |                 **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------------------|-----------------------------:|
| **📏 2 [burst](../../../rule/combat/burst.md)**                 | **🎯 Each ally in the area** |

**Effect:** The targets share 6 of their [Heroic Resource](../../../rule/resource/heroic-resource.md) among themselves, as you determine. A target can't gain more than 3 of their [Heroic Resource](../../../rule/resource/heroic-resource.md) this way. After using this ability, you can't gain any clarity until the end of the next [combat round](../../../rule/combat/combat-round.md).

## 9th-Level Telekinesis Abilities

Choose one of the following abilities.

### Fulcrum {data-scc="mcdm.heroes.v1/feature.ability.talent.level-9/fulcrum" data-cost="11 Clarity" data-subclass="telekinesis"}


*You precisely manipulate the creatures around you.*

| **Area, Psionic, Telekinesis** |                          **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------|-----------------------------------------:|
| **📏 Special**                 | **🎯 Each enemy and object in the area** |

**Effect:** Make a [power roll](../../../rule/dice/power-roll.md) to determine the area of this ability. Each target is vertical [pushed](../../../movement/forced-movement.md) 6 squares. You can target only objects of [size](../../../rule/character/size.md) 1L or smaller.

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 2 [burst](../../../rule/combat/burst.md)
- **12-16:** 3 [burst](../../../rule/combat/burst.md)
- **17+:** 4 [burst](../../../rule/combat/burst.md)

**Strained:** You can choose to reduce the size of the [burst](../../../rule/combat/burst.md) by 2 (to a minimum of 1 [burst](../../../rule/combat/burst.md)) to give the [forced movement](../../../movement/forced-movement.md) [distance](../../../rule/combat/distance.md) a +2 [bonus](../../../rule/dice/bonuses-and-penalties.md). You take half the total damage all targets take from [forced movement](../../../movement/forced-movement.md).

### Gravitic Nova {data-scc="mcdm.heroes.v1/feature.ability.talent.level-9/gravitic-nova" data-cost="11 Clarity" data-subclass="telekinesis"}


*Unbridled psionic energy erupts from your body and flashes outward, hurling your foes back.*

| **Area, Psionic, Telekinesis** |                          **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------|-----------------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**                 | **🎯 Each enemy and object in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 6 damage; [push](../../../movement/forced-movement.md) 7
- **12-16:** 9 damage; [push](../../../movement/forced-movement.md) 10
- **17+:** 13 damage; [push](../../../movement/forced-movement.md) 15

**Effect:** On a [critical hit](../../../rule/combat/critical-hit.md), the size of the area increases by 3, and this ability deals an extra 10 damage.

**Strained:** You are [weakened](../../../condition/weakened.md) (save ends). If you scored a [critical hit](../../../rule/combat/critical-hit.md) with this ability, you die.

## 9th-Level Telepathy Abilities

Choose one of the following abilities.

### Resonant Mind Spike {data-scc="mcdm.heroes.v1/feature.ability.talent.level-9/resonant-mind-spike" data-cost="11 Clarity" data-subclass="telepathy"}


*You fire a telepathic bolt empowered by every consciousness within reach directly into your foe's mind.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Telepathy** |     **[Main action](../../../rule/combat/turn.md)** |
| ------------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 15 + R psychic damage
- **12-16:** 24 + R psychic damage
- **17+:** 28 + R psychic damage

**Effect:** This ability ignores [cover](../../../rule/combat/cover.md) and [concealment](../../../rule/combat/concealment.md).

**Strained:** The [ability roll](../../../rule/dice/ability-roll.md) scores a [critical hit](../../../rule/combat/critical-hit.md) on a natural 17 or higher. You take half the damage the target takes, and you can't reduce this damage in any way.

### Synaptic Terror {data-scc="mcdm.heroes.v1/feature.ability.talent.level-9/synaptic-terror" data-cost="11 Clarity" data-subclass="telepathy"}


*You project a terrifying image into the brains of your foes, and their fear psionically invigorates your allies.*

| **Area, Psionic, Telepathy** |                        **[Main action](../../../rule/combat/turn.md)** |
|------------------------------|---------------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**               | **🎯 Each ally and enemy in the area** |

**Effect:** You and each target ally can't obtain lower than a tier 2 outcome on [power rolls](../../../rule/dice/power-roll.md) until the start of your next [turn](../../../rule/combat/turn.md). Each target enemy is affected by the ability's [power roll](../../../rule/dice/power-roll.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** R < WEAK, [frightened](../../../condition/frightened.md) (save ends)
- **12-16:** R < AVERAGE, [frightened](../../../condition/frightened.md) (save ends)
- **17+:** R < STRONG, [frightened](../../../condition/frightened.md) (save ends)

**Strained:** You can't use this ability if doing so would cause you to have negative clarity.
