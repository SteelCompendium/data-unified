---
class: "null"
effects:
    - effect: Your [null tradition](../level-1/null-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 9th-Level Chronokinetic Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Cryokinetic Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Metakinetic Abilities

        Choose one of the following abilities.
level: "9"
name: 9th-Level Tradition Ability
scc: mcdm.heroes.v1/feature.null.level-9/9th-level-tradition-ability
type: feature
---

Your [null tradition](../level-1/null-tradition.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 9th-Level Chronokinetic Abilities

Choose one of the following abilities.

### Arrestor Cycle {data-scc="mcdm.heroes.v1/feature.ability.null.level-9/arrestor-cycle" data-cost="11 Discipline" data-subclass="chronokinetic" data-subtype="triggered"}


*You trap your foe in a looping cycle of time, where they relive the last few seconds over and over again.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)** |  **Free [triggered](../../../rule/combat/triggered-action.md)** |
|---------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**    | **🎯 One creature** |

**Trigger:** The triggering creature starts their [turn](../../../rule/combat/turn.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** I < WEAK, the target loses their [turn](../../../rule/combat/turn.md)
- **12-16:** I < AVERAGE, the target loses their [turn](../../../rule/combat/turn.md)
- **17+:** I < STRONG, the target loses their [turn](../../../rule/combat/turn.md)

**Effect:** If the target loses their [turn](../../../rule/combat/turn.md), the round continues as if they had acted. A target who doesn't lose their [turn](../../../rule/combat/turn.md) takes psychic damage equal to twice your [Intuition](../../../rule/character/intuition.md) score for each main action they take until the end of their next [turn](../../../rule/combat/turn.md).

### Time Loop {data-scc="mcdm.heroes.v1/feature.ability.null.level-9/time-loop" data-cost="11 Discipline" data-subclass="chronokinetic" data-subtype="triggered"}


*You show shadows what true speed is.*

| **Psionic** | **Free [triggered](../../../rule/combat/triggered-action.md)** |
|-------------|-------------------:|
| **📏 Self** |        **🎯 Self** |

**Trigger:** Another creature on the encounter map ends their [turn](../../../rule/combat/turn.md).

**Effect:** You take a bonus [turn](../../../rule/combat/turn.md) immediately after the triggering creature. This ability can be used only once per [combat round](../../../rule/combat/combat-round.md).

## 9th-Level Cryokinetic Abilities

Choose one of the following abilities.

### Absolute Zero {data-scc="mcdm.heroes.v1/feature.ability.null.level-9/absolute-zero" data-cost="11 Discipline" data-subclass="cryokinetic"}


*You become the coldest thing in the timescape.*

| **Psionic** | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------|-------------:|
| **📏 Self** |  **🎯 Self** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** You gain 20 [temporary Stamina](../../../rule/health/temporary-stamina.md).
- **12-16:** You gain 30 [temporary Stamina](../../../rule/health/temporary-stamina.md).
- **17+:** You gain 40 [temporary Stamina](../../../rule/health/temporary-stamina.md).

**Effect:** Until the end of the encounter or until you are dead, you become an avatar of uttermost cold. You gain immunity to all damage equal to the cold [damage immunity](../../../rule/damage/damage-immunity.md) granted by your [Entropic Adaptability](../level-2/entropic-adaptability.md) trait, you ignore the negative effects of [dying](../../../rule/health/dying.md), and you have a +2 [bonus](../../../rule/dice/bonuses-and-penalties.md) to [potencies](../../../rule/character/potency.md).

### Heat Drain {data-scc="mcdm.heroes.v1/feature.ability.null.level-9/heat-drain" data-cost="11 Discipline" data-subclass="cryokinetic"}


*You drain all the heat from the target.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md)** |        **[Maneuver](../../../rule/combat/turn.md)** |
|----------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**             | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 8 + I cold damage; M < WEAK, [restrained](../../../condition/restrained.md) (save ends)
- **12-16:** 11 + I cold damage; M < AVERAGE, [restrained](../../../condition/restrained.md) (save ends)
- **17+:** 15 + I cold damage; M < STRONG, [restrained](../../../condition/restrained.md) (save ends)

**Effect:** While [restrained](../../../condition/restrained.md) this way, the target takes cold damage equal to your [Intuition](../../../rule/character/intuition.md) score at the start of each of your [turns](../../../rule/combat/turn.md). Additionally, whenever the target damages another creature while [restrained](../../../condition/restrained.md) this way, any [potency](../../../rule/character/potency.md) associated with the damage is reduced by 2.

## 9th-Level Metakinetic Abilities

Choose one of the following abilities.

### Inertial Absorption {data-scc="mcdm.heroes.v1/feature.ability.null.level-9/inertial-absorption" data-cost="11 Discipline" data-subclass="metakinetic" data-subtype="triggered"}


*You absorb an attack to empower your body.*

| **Psionic** |                  **Free [triggered](../../../rule/combat/triggered-action.md)** |
| -----------------------------|------------------------------------:|
| **📏 Self** |  **🎯 Self** |

**Trigger:** Another creature damages you using an ability.

**Effect:** You take half the damage, negate any effects associated with the damage for you, and gain 3 [surges](../../../rule/resource/surge.md).

### Realitas {data-scc="mcdm.heroes.v1/feature.ability.null.level-9/realitas" data-cost="11 Discipline" data-subclass="metakinetic"}


*Your essential hyperreality disrupts your enemy's connection to existence.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 7 + A psychic damage; I < WEAK, [dazed](../../../condition/dazed.md)
- **12-16:** 10 + A psychic damage; I < AVERAGE, [dazed](../../../condition/dazed.md)
- **17+:** 13 + A psychic damage; I < STRONG, [dazed](../../../condition/dazed.md)

**Effect:** While [dazed](../../../condition/dazed.md) this way, the target takes psychic damage equal to twice your [Intuition](../../../rule/character/intuition.md) score at the start of each of your [turns](../../../rule/combat/turn.md). If this ability causes a creature who is not a leader or solo creature to become [winded](../../../rule/health/winded.md), they are instead reduced to 0 [Stamina](../../../rule/health/stamina.md). Any creature reduced to 0 [Stamina](../../../rule/health/stamina.md) by this ability is forgotten by all creatures of your level or lower in the timescape who are not present in the encounter. Loved ones of the forgotten creature retain a faint sense of melancholy. This effect can be reversed only at the Director's discretion.
