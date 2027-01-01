---
class: beastheart
effects:
    - effect: Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 9 ferocity to use.
level: "5"
name: 9-Ferocity Ability
scc: mcdm.beastheart.v1/feature.beastheart.level-5/9-ferocity-ability
type: feature
---

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 9 ferocity to use.

## Deadshot {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-5/deadshot" data-cost="9 Ferocity"}

*You channel your companion's feral senses to take the perfect shot.*

| **Beastheart, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 15**                       | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 12 + I damage
- **12-16:** 18 + I damage
- **17+:** 30 + I damage

**Effect:** If you are hidden, you remain hidden after the [strike](../../../rule/combat/strike.md).

## Dogpile {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-5/dogpile" data-cost="9 Ferocity"}

*You and your allies surround your enemy like a pack of wolves, mobbing them and pulling them down.*

| **Beastheart, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                        | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 10 + M damage; M < WEAK [grabbed](../../../condition/grabbed.md) and [prone](../../../condition/prone.md)
- **12-16:** 15 + M damage; M < AVERAGE [grabbed](../../../condition/grabbed.md) and [prone](../../../condition/prone.md)
- **17+:** 20 + M damage; M < STRONG [grabbed](../../../condition/grabbed.md) and [prone](../../../condition/prone.md)

**Effect:** Each ally [adjacent](../../../rule/combat/adjacent.md) to the target can use a free [triggered action](../../../rule/combat/triggered-action.md) to deal damage to the target equal to their highest [characteristic](../../../rule/character/characteristic.md) score.

## One, Two, Three, Heave {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-5/one-two-three-heave" data-cost="9 Ferocity"}

*Harnessing your companion's strength, you send your foe flying.*

| **Beastheart, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** | **[Main action](../../../rule/combat/turn.md)** |
|---------------------------------------|----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                        | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 10 + M damage; vertical [push](../../../movement/forced-movement.md) 4; [prone](../../../condition/prone.md)
- **12-16:** 15 + M damage; vertical [push](../../../movement/forced-movement.md) 6; [prone](../../../condition/prone.md)
- **17+:** 20 + M damage; vertical [push](../../../movement/forced-movement.md) 8; [prone](../../../condition/prone.md)

**Effect:** If your companion is [adjacent](../../../rule/combat/adjacent.md) to the target, this [forced movement](../../../movement/forced-movement.md) can ignore the target's [stability](../../../rule/character/stability.md).

## Rip Them Apart! {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-5/rip-them-apart" data-cost="9 Ferocity"}

*In a gruesome display, you and your companion rip off a pinned enemy's limb or other body part and toss it away.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** | **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 11 + M damage; M < WEAK [bleeding](../../../condition/bleeding.md) (save ends)
- **12-16:** 17 + M damage; M < AVERAGE [bleeding](../../../condition/bleeding.md) (save ends)
- **17+:** 22 + M damage; M < STRONG [bleeding](../../../condition/bleeding.md) (save ends)

**Effect:** If the target is [grabbed](../../../condition/grabbed.md) by your partner, the target takes extra damage equal to your [Might](../../../rule/character/might.md) score plus your partner's [Might](../../../rule/character/might.md) score. If the target is reduced to 0 [Stamina](../../../rule/health/stamina.md) by this ability, each enemy within 2 squares who has P < AVERAGE is [frightened](../../../condition/frightened.md) (save ends).
