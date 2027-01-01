---
class: censor
effects:
    - effect: Your [censor order](../level-1/censor-order.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 6th-Level Exorcist Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Oracle Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Paragon Abilities

        Choose one of the following abilities.
level: "6"
name: 6th-Level Order Ability
scc: mcdm.heroes.v1/feature.censor.level-6/6th-level-order-ability
type: feature
---

Your [censor order](../level-1/censor-order.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 6th-Level Exorcist Abilities

Choose one of the following abilities.

### Begone! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-6/begone" data-cost="9 Wrath" data-subclass="exorcist"}


*You terrify your enemies into retreating, creating chaos in their ranks.*

| **Area, Magic** |               **[Main action](../../../rule/combat/turn.md)** |
|-----------------|------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**  | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 4 psychic damage; [slide](../../../movement/forced-movement.md) 3
- **12-16:** 6 psychic damage; [slide](../../../movement/forced-movement.md) 5
- **17+:** 8 psychic damage; [slide](../../../movement/forced-movement.md) 7

### Pain of Your Own Making {data-scc="mcdm.heroes.v1/feature.ability.censor.level-6/pain-of-your-own-making" data-cost="9 Wrath" data-subclass="exorcist" data-subtype="triggered"}


*You reverse the effects from an evildoer.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** |      **Free [triggered](../../../rule/combat/triggered-action.md)** |
|-------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  | **🎯 Self or one ally** |

**Trigger:** The target gains a [condition](../../../rule/combat/condition.md) or effect that is ended by a [saving throw](../../../rule/general/saving-throw.md) or that ends at the end of their [turn](../../../rule/combat/turn.md).

**Effect:** The effect ends on the target and is applied to the creature who imposed the effect on them. That creature also takes damage equal to three times your [Presence](../../../rule/character/presence.md) score.

## 6th-Level Oracle Abilities

Choose one of the following abilities.

### Burden of Evil {data-scc="mcdm.heroes.v1/feature.ability.censor.level-6/burden-of-evil" data-cost="9 Wrath" data-subclass="oracle"}


*You reveal a vision of your enemies' fate that causes them to scramble as it staggers them.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |         **[Maneuver](../../../rule/combat/turn.md)** |
|---------------------------|---------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**          | **🎯 Three enemies** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** [Slide](../../../movement/forced-movement.md) 3; I < WEAK, [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** [Slide](../../../movement/forced-movement.md) 5; I < AVERAGE, [dazed](../../../condition/dazed.md) (save ends)
- **17+:** [Slide](../../../movement/forced-movement.md) 7; I < STRONG, [dazed](../../../condition/dazed.md) (save ends)

### Edict of Peace {data-scc="mcdm.heroes.v1/feature.ability.censor.level-6/edict-of-peace" data-cost="9 Wrath" data-subclass="oracle"}


*You anticipate your foes' moves and deny them.*

| **Area, Magic** |                  **[Maneuver](../../../rule/combat/turn.md)** |
|-----------------|------------------------------:|
| **📏 3 [aura](../../../rule/combat/aura.md)**   | **🎯 Each enemy in the area** |

**Effect:** Until the end of the encounter or until you are [dying](../../../rule/health/dying.md), whenever any target takes a [triggered action](../../../rule/combat/triggered-action.md) or a free [triggered action](../../../rule/combat/triggered-action.md), that action is negated and the target takes holy damage equal to your [Presence](../../../rule/character/presence.md) score.

## 6th-Level Paragon Abilities

Choose one of the following abilities.

### Congregation {data-scc="mcdm.heroes.v1/feature.ability.censor.level-6/congregation" data-cost="9 Wrath" data-subclass="paragon"}


*You focus your allies' wrath on a chosen foe.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |   **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 8 + M damage; as a free [triggered action](../../../rule/combat/triggered-action.md), one ally within 10 squares of the target can use a [strike](../../../rule/combat/strike.md) [signature ability](../../../rule/combat/signature-ability.md) against the target
- **12-16:** 12 + M damage; as a free [triggered action](../../../rule/combat/triggered-action.md), one ally within 10 squares of the target can use a [strike](../../../rule/combat/strike.md) [signature ability](../../../rule/combat/signature-ability.md) that gains an [edge](../../../rule/dice/edge.md) against the target
- **17+:** 16 + M damage; as a free [triggered action](../../../rule/combat/triggered-action.md), two allies within 10 squares of the target can each use a [strike](../../../rule/combat/strike.md) [signature ability](../../../rule/combat/signature-ability.md) that gains an [edge](../../../rule/dice/edge.md) against the target

**Effect:** Each ally can [shift](../../../movement/shifting.md) up to 2 squares and gains 2 [surges](../../../rule/resource/surge.md) before making the [strike](../../../rule/combat/strike.md).

### Intercede {data-scc="mcdm.heroes.v1/feature.ability.censor.level-6/intercede" data-cost="9 Wrath" data-subclass="paragon" data-subtype="triggered"}


*You take your ally's place.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** | **Free [triggered](../../../rule/combat/triggered-action.md)** |
|-------------------|-------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  |    **🎯 One ally** |

**Trigger:** A creature makes a [strike](../../../rule/combat/strike.md) against the target.

**Effect:** The target is unaffected by the [strike](../../../rule/combat/strike.md) and you become the target instead, even if you aren't a valid target for it. You take half the damage from the [strike](../../../rule/combat/strike.md), and the target gains 3 [surges](../../../rule/resource/surge.md).
