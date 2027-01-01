---
class: tactician
effects:
    - effect: Your [tactical doctrine](../level-1/tactical-doctrine.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 6th-Level Insurgent Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Mastermind Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Vanguard Abilities

        Choose one of the following abilities.
level: "6"
name: 6th-Level Doctrine Ability
scc: mcdm.heroes.v1/feature.tactician.level-6/6th-level-doctrine-ability
type: feature
---

Your [tactical doctrine](../level-1/tactical-doctrine.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 6th-Level Insurgent Abilities

Choose one of the following abilities.

### Coordinated Execution {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-6/coordinated-execution" data-cost="9 Focus" data-subclass="insurgent" data-subtype="triggered"}


*You direct your ally to make a killing blow.*

| **[Ranged](../../../rule/combat/ranged.md)**       | **Free [triggered](../../../rule/combat/triggered-action.md)** |
|------------------|-------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10** |    **🎯 One ally** |

**Trigger:** The target uses an ability to deal [rolled damage](../../../rule/damage/rolled-damage.md) to a creature while hidden.

**Effect:** If the target of the triggering ability is not a leader or solo creature, they are reduced to 0 [Stamina](../../../rule/health/stamina.md). If the target of the triggering ability is a minion, the entire squad is killed. If the target of the triggering ability is a leader or solo creature, the triggering ability's [power roll](../../../rule/dice/power-roll.md) automatically obtains a tier 3 outcome.

### Panic in Their Lines {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-6/panic-in-their-lines" data-cost="9 Focus" data-subclass="insurgent"}


*You confuse your foes, causing them to turn on each other.*

| **[Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon** |      **[Main action](../../../rule/combat/turn.md)** |
|-----------------------------------|---------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**        | **🎯 Two creatures** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 6 + M damage; [slide](../../../movement/forced-movement.md) 1
- **12-16:** 9 + M damage; [slide](../../../movement/forced-movement.md) 3
- **17+:** 13 + M damage; [slide](../../../movement/forced-movement.md) 5

**Effect:** If a target is [force moved](../../../movement/forced-movement.md) into another creature, they must make a [free strike](../../common/main-actions/free-strike.md) against that creature.

## 6th-Level Mastermind Abilities

Choose one of the following abilities.

### Battle Plan {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-6/battle-plan" data-cost="9 Focus" data-subclass="mastermind"}


*With new understanding of your foes, you create the perfect plan to win the battle.*

| **[Ranged](../../../rule/combat/ranged.md)**       |           **[Maneuver](../../../rule/combat/turn.md)** |
|------------------|-----------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10** | **🎯 Three creatures** |

**Effect:** Each target is marked by you. Immediately and until the end of the encounter, the Director tells you if any creatures marked by you have [damage immunity](../../../rule/damage/damage-immunity.md) or weakness and the value of that immunity or weakness. Additionally, you and each ally within 3 squares of you gains 2 [surges](../../../rule/resource/surge.md).

**Mark Benefit:** Until the end of the encounter, whenever you or any ally makes a [strike](../../../rule/combat/strike.md) against a creature marked by you, you can spend 2 focus to make the [strike](../../../rule/combat/strike.md) ignore [damage immunity](../../../rule/damage/damage-immunity.md) and deal extra damage equal to three times your [Reason](../../../rule/character/reason.md) score.

### Hustle! {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-6/hustle" data-cost="9 Focus" data-subclass="mastermind"}


*You and your allies coordinate to form a new battle line.*

| **Area**       |                          **[Maneuver](../../../rule/combat/turn.md)** |
|----------------|--------------------------------------:|
| **📏 2 [burst](../../../rule/combat/burst.md)** | **🎯 Self and each ally in the area** |

**Effect:** You mark two enemies within 10 squares of you. Each target can [shift](../../../movement/shifting.md) up to their [speed](../../../rule/character/speed.md). You and each target gain 2 [surges](../../../rule/resource/surge.md).

## 6th-Level Vanguard Abilities

Choose one of the following abilities.

### Instant Retaliation {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-6/instant-retaliation" data-cost="9 Focus" data-subclass="vanguard" data-subtype="triggered"}


*You parry with almost [supernatural](../../../rule/general/supernatural.md) speed.*

| **[Melee](../../../rule/combat/melee.md), Weapon** | **Free [triggered](../../../rule/combat/triggered-action.md)** |
| ------------------------------------|-------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                   |    **🎯 One ally** |

**Trigger:** A creature deals damage to the target.

**Effect:** The target takes half the damage. You then make a [power roll](../../../rule/dice/power-roll.md) against the triggering creature.

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** A < WEAK, [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** A < AVERAGE, [dazed](../../../condition/dazed.md) (save ends)
- **17+:** A < STRONG, [dazed](../../../condition/dazed.md) (save ends)

### To Me Squad! {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-6/to-me-squad" data-cost="9 Focus" data-subclass="vanguard"}


*You lead your allies in a charge.*

| **Charge, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|-----------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                    | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 6 + M damage; one ally within 10 squares can use the [Charge](../../common/main-actions/charge.md) main action as a free [triggered action](../../../rule/combat/triggered-action.md), and can use a [melee](../../../rule/combat/melee.md) [strike](../../../rule/combat/strike.md) [signature ability](../../../rule/combat/signature-ability.md) instead of a [free strike](../../common/main-actions/free-strike.md) for the charge
- **12-16:** 9 + M damage; one ally within 10 squares can use the [Charge](../../common/main-actions/charge.md) main action as a free [triggered action](../../../rule/combat/triggered-action.md), and can use a [melee](../../../rule/combat/melee.md) [strike](../../../rule/combat/strike.md) [signature ability](../../../rule/combat/signature-ability.md) that gains an [edge](../../../rule/dice/edge.md) instead of a [free strike](../../common/main-actions/free-strike.md) for the charge
- **17+:** 13 + M damage; two allies within 10 squares can use the [Charge](../../common/main-actions/charge.md) main action as a free [triggered action](../../../rule/combat/triggered-action.md), and can each use a [melee](../../../rule/combat/melee.md) [strike](../../../rule/combat/strike.md) [signature ability](../../../rule/combat/signature-ability.md) that gains an [edge](../../../rule/dice/edge.md) instead of a [free strike](../../common/main-actions/free-strike.md) for the charge

**Effect:** If the target is hit with two or more strikes as part of this ability and they have R < STRONG, they are [dazed](../../../condition/dazed.md) (save ends). If the target is reduced to 0 [Stamina](../../../rule/health/stamina.md) before one or both allies has made their [strike](../../../rule/combat/strike.md), the ally or allies can pick a different target.
