---
action_type: feature
class: conduit
effects:
    - effect: Your choice of domains provides you with two additional ways to earn piety during combat, as triggered by specific events. You might even have a single event trigger both your piety effects. For example, the Sun domain grants piety when a nearby creature takes fire or holy damage, while the War domain grants piety when a nearby creature takes damage of 10 + your level or higher. If you have both those domains and a nearby creature takes an appropriate amount of fire damage, you gain piety from both your domains.
    - effect: Additionally, whenever you activate a domain effect by praying for piety, you can choose one of your domains and have that domain's prayer effect take effect immediately.
    - effect: |-
        ###### Creation Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares uses an area ability.
        - **Prayer Effect:** You summon the forces of creation and create a wall of stone within 10 squares whose [size](../../../rule/character/size.md) is 5 + your [Intuition](../../../rule/character/intuition.md) score. The wall lasts until the end of the encounter.
    - effect: |-
        ###### Death Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares who isn't a minion is reduced to 0 [Stamina](../../../rule/health/stamina.md), or the first time in an encounter that a solo creature within 10 squares becomes [winded](../../../rule/health/winded.md).
        - **Prayer Effect:** You inflict a deadly curse on up to two enemies within 10 squares of you. Each target takes corruption damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Fate Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that an ally within 10 squares obtains a tier 3 outcome on a [power roll](../../../rule/dice/power-roll.md), or an enemy within 10 squares obtains a tier 1 outcome on a [power roll](../../../rule/dice/power-roll.md).
        - **Prayer Effect:** You call on the forces of fate to create a reliable future. Choose a creature within 10 squares. That creature automatically obtains a tier 1 or tier 3 outcome (your choice) on their next [power roll](../../../rule/dice/power-roll.md) made before the end of the encounter.
    - effect: |-
        ###### Knowledge Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that the Director spends Malice (see *Draw Steel: Monsters*).
        - **Prayer Effect:** Choose up to five allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 1 [surge](../../../rule/resource/surge.md).
    - effect: |-
        ###### Life Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares regains [Stamina](../../../rule/health/stamina.md).
        - **Prayer Effect:** Choose yourself or one ally within 10 squares. That character can spend a [Recovery](../../../rule/health/recoveries.md), can end one effect on them that is ended by a [saving throw](../../../rule/general/saving-throw.md) or that ends at the end of their [turn](../../../rule/combat/turn.md), or can stand up if they are [prone](../../../condition/prone.md). Alternatively, you or one ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Love Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares uses the [Aid Attack](../../common/maneuvers/aid-attack.md) maneuver or an ability that targets an ally.
        - **Prayer Effect:** Each ally within 10 squares of you gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Nature Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes acid, cold, fire, lightning, poison, or sonic damage.
        - **Prayer Effect:** Vines whip up from the floor or ground within 10 squares, wrapping around a number of creatures equal to your [Intuition](../../../rule/character/intuition.md) score. You can [slide](../../../movement/forced-movement.md) each creature up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score. The vines then fade away.
    - effect: |-
        ###### Protection Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md), or uses a [triggered action](../../../rule/combat/triggered-action.md) to reduce incoming damage or to impose a [bane](../../../rule/dice/bane.md) or double [bane](../../../rule/dice/bane.md) on an enemy's [power roll](../../../rule/dice/power-roll.md).
        - **Prayer Effect:** One ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to four times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Storm Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares is [force moved](../../../movement/forced-movement.md).
        - **Prayer Effect:** Each enemy in a 3 [cube](../../../rule/combat/cube.md) within 10 squares takes lightning damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Sun Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares takes fire or holy damage.
        - **Prayer Effect:** One enemy within 10 squares takes fire damage equal to three times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Trickery Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes the [Aid Attack](../../common/maneuvers/aid-attack.md) or [Hide](../../common/maneuvers/hide.md) maneuver.
        - **Prayer Effect:** You [slide](../../../movement/forced-movement.md) one creature within 10 squares of you up to a number of squares equal to 5 + your [conduit](../../../class/conduit.md) level.
    - effect: |-
        ###### War Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes damage greater than 10 + your level in a single [turn](../../../rule/combat/turn.md).
        - **Prayer Effect:** Choose up to three allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 2 [surges](../../../rule/resource/surge.md).
feature_type: feature
file_basename: domain-piety-and-effects
file_dpath: feature/conduit/level-1
item_id: domain-piety-and-effects
item_name: Domain Piety and Effects
level: "1"
name: Domain Piety and Effects
scc: mcdm.heroes.v1/feature.conduit.level-1/domain-piety-and-effects
source: mcdm.heroes.v1
type: feature
---

```ds-feature
effects:
    - effect: Your choice of domains provides you with two additional ways to earn piety during combat, as triggered by specific events. You might even have a single event trigger both your piety effects. For example, the Sun domain grants piety when a nearby creature takes fire or holy damage, while the War domain grants piety when a nearby creature takes damage of 10 + your level or higher. If you have both those domains and a nearby creature takes an appropriate amount of fire damage, you gain piety from both your domains.
    - effect: Additionally, whenever you activate a domain effect by praying for piety, you can choose one of your domains and have that domain's prayer effect take effect immediately.
    - effect: |-
        ###### Creation Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares uses an area ability.
        - **Prayer Effect:** You summon the forces of creation and create a wall of stone within 10 squares whose [size](../../../rule/character/size.md) is 5 + your [Intuition](../../../rule/character/intuition.md) score. The wall lasts until the end of the encounter.
    - effect: |-
        ###### Death Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares who isn't a minion is reduced to 0 [Stamina](../../../rule/health/stamina.md), or the first time in an encounter that a solo creature within 10 squares becomes [winded](../../../rule/health/winded.md).
        - **Prayer Effect:** You inflict a deadly curse on up to two enemies within 10 squares of you. Each target takes corruption damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Fate Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that an ally within 10 squares obtains a tier 3 outcome on a [power roll](../../../rule/dice/power-roll.md), or an enemy within 10 squares obtains a tier 1 outcome on a [power roll](../../../rule/dice/power-roll.md).
        - **Prayer Effect:** You call on the forces of fate to create a reliable future. Choose a creature within 10 squares. That creature automatically obtains a tier 1 or tier 3 outcome (your choice) on their next [power roll](../../../rule/dice/power-roll.md) made before the end of the encounter.
    - effect: |-
        ###### Knowledge Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that the Director spends Malice (see *Draw Steel: Monsters*).
        - **Prayer Effect:** Choose up to five allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 1 [surge](../../../rule/resource/surge.md).
    - effect: |-
        ###### Life Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares regains [Stamina](../../../rule/health/stamina.md).
        - **Prayer Effect:** Choose yourself or one ally within 10 squares. That character can spend a [Recovery](../../../rule/health/recoveries.md), can end one effect on them that is ended by a [saving throw](../../../rule/general/saving-throw.md) or that ends at the end of their [turn](../../../rule/combat/turn.md), or can stand up if they are [prone](../../../condition/prone.md). Alternatively, you or one ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Love Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares uses the [Aid Attack](../../common/maneuvers/aid-attack.md) maneuver or an ability that targets an ally.
        - **Prayer Effect:** Each ally within 10 squares of you gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Nature Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes acid, cold, fire, lightning, poison, or sonic damage.
        - **Prayer Effect:** Vines whip up from the floor or ground within 10 squares, wrapping around a number of creatures equal to your [Intuition](../../../rule/character/intuition.md) score. You can [slide](../../../movement/forced-movement.md) each creature up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score. The vines then fade away.
    - effect: |-
        ###### Protection Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md), or uses a [triggered action](../../../rule/combat/triggered-action.md) to reduce incoming damage or to impose a [bane](../../../rule/dice/bane.md) or double [bane](../../../rule/dice/bane.md) on an enemy's [power roll](../../../rule/dice/power-roll.md).
        - **Prayer Effect:** One ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to four times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Storm Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares is [force moved](../../../movement/forced-movement.md).
        - **Prayer Effect:** Each enemy in a 3 [cube](../../../rule/combat/cube.md) within 10 squares takes lightning damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Sun Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares takes fire or holy damage.
        - **Prayer Effect:** One enemy within 10 squares takes fire damage equal to three times your [Intuition](../../../rule/character/intuition.md) score.
    - effect: |-
        ###### Trickery Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes the [Aid Attack](../../common/maneuvers/aid-attack.md) or [Hide](../../common/maneuvers/hide.md) maneuver.
        - **Prayer Effect:** You [slide](../../../movement/forced-movement.md) one creature within 10 squares of you up to a number of squares equal to 5 + your [conduit](../../../class/conduit.md) level.
    - effect: |-
        ###### War Domain Piety and Effect

        - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes damage greater than 10 + your level in a single [turn](../../../rule/combat/turn.md).
        - **Prayer Effect:** Choose up to three allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 2 [surges](../../../rule/resource/surge.md).
feature_type: feature
metadata:
    class: conduit
    effects:
        - effect: Your choice of domains provides you with two additional ways to earn piety during combat, as triggered by specific events. You might even have a single event trigger both your piety effects. For example, the Sun domain grants piety when a nearby creature takes fire or holy damage, while the War domain grants piety when a nearby creature takes damage of 10 + your level or higher. If you have both those domains and a nearby creature takes an appropriate amount of fire damage, you gain piety from both your domains.
        - effect: Additionally, whenever you activate a domain effect by praying for piety, you can choose one of your domains and have that domain's prayer effect take effect immediately.
        - effect: |-
            ###### Creation Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares uses an area ability.
            - **Prayer Effect:** You summon the forces of creation and create a wall of stone within 10 squares whose [size](../../../rule/character/size.md) is 5 + your [Intuition](../../../rule/character/intuition.md) score. The wall lasts until the end of the encounter.
        - effect: |-
            ###### Death Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares who isn't a minion is reduced to 0 [Stamina](../../../rule/health/stamina.md), or the first time in an encounter that a solo creature within 10 squares becomes [winded](../../../rule/health/winded.md).
            - **Prayer Effect:** You inflict a deadly curse on up to two enemies within 10 squares of you. Each target takes corruption damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.
        - effect: |-
            ###### Fate Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that an ally within 10 squares obtains a tier 3 outcome on a [power roll](../../../rule/dice/power-roll.md), or an enemy within 10 squares obtains a tier 1 outcome on a [power roll](../../../rule/dice/power-roll.md).
            - **Prayer Effect:** You call on the forces of fate to create a reliable future. Choose a creature within 10 squares. That creature automatically obtains a tier 1 or tier 3 outcome (your choice) on their next [power roll](../../../rule/dice/power-roll.md) made before the end of the encounter.
        - effect: |-
            ###### Knowledge Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that the Director spends Malice (see *Draw Steel: Monsters*).
            - **Prayer Effect:** Choose up to five allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 1 [surge](../../../rule/resource/surge.md).
        - effect: |-
            ###### Life Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares regains [Stamina](../../../rule/health/stamina.md).
            - **Prayer Effect:** Choose yourself or one ally within 10 squares. That character can spend a [Recovery](../../../rule/health/recoveries.md), can end one effect on them that is ended by a [saving throw](../../../rule/general/saving-throw.md) or that ends at the end of their [turn](../../../rule/combat/turn.md), or can stand up if they are [prone](../../../condition/prone.md). Alternatively, you or one ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.
        - effect: |-
            ###### Love Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares uses the [Aid Attack](../../common/maneuvers/aid-attack.md) maneuver or an ability that targets an ally.
            - **Prayer Effect:** Each ally within 10 squares of you gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.
        - effect: |-
            ###### Nature Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes acid, cold, fire, lightning, poison, or sonic damage.
            - **Prayer Effect:** Vines whip up from the floor or ground within 10 squares, wrapping around a number of creatures equal to your [Intuition](../../../rule/character/intuition.md) score. You can [slide](../../../movement/forced-movement.md) each creature up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score. The vines then fade away.
        - effect: |-
            ###### Protection Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md), or uses a [triggered action](../../../rule/combat/triggered-action.md) to reduce incoming damage or to impose a [bane](../../../rule/dice/bane.md) or double [bane](../../../rule/dice/bane.md) on an enemy's [power roll](../../../rule/dice/power-roll.md).
            - **Prayer Effect:** One ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to four times your [Intuition](../../../rule/character/intuition.md) score.
        - effect: |-
            ###### Storm Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares is [force moved](../../../movement/forced-movement.md).
            - **Prayer Effect:** Each enemy in a 3 [cube](../../../rule/combat/cube.md) within 10 squares takes lightning damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.
        - effect: |-
            ###### Sun Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares takes fire or holy damage.
            - **Prayer Effect:** One enemy within 10 squares takes fire damage equal to three times your [Intuition](../../../rule/character/intuition.md) score.
        - effect: |-
            ###### Trickery Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes the [Aid Attack](../../common/maneuvers/aid-attack.md) or [Hide](../../common/maneuvers/hide.md) maneuver.
            - **Prayer Effect:** You [slide](../../../movement/forced-movement.md) one creature within 10 squares of you up to a number of squares equal to 5 + your [conduit](../../../class/conduit.md) level.
        - effect: |-
            ###### War Domain Piety and Effect

            - **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes damage greater than 10 + your level in a single [turn](../../../rule/combat/turn.md).
            - **Prayer Effect:** Choose up to three allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 2 [surges](../../../rule/resource/surge.md).
    level: "1"
    name: Domain Piety and Effects
    scc: mcdm.heroes.v1/feature.conduit.level-1/domain-piety-and-effects
    type: feature
name: Domain Piety and Effects
type: feature
```
