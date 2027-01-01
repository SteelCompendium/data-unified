---
class: conduit
effects:
    - effect: Your deity grants you a [Heroic Resource](../../../rule/resource/heroic-resource.md) called piety, letting you heal and empower your allies, and unleash holy power upon your foes.
    - effect: |-
        ##### Piety in Combat

        At the start of a combat encounter or some other stressful situation tracked in [combat rounds](../../../rule/combat/combat-round.md) (as determined by the Director), you gain piety equal to your [Victories](../../../rule/resource/victories.md). At the start of each of your [turns](../../../rule/combat/turn.md) during combat, you gain 1d3 piety.
    - effect: 'Additionally, you can gain more piety by praying to the gods—but beware! Doing so can easily draw their ire, as the gods hate to be annoyed. Before you roll to gain piety at the start of your [turn](../../../rule/combat/turn.md), you can pray (no action required). If you do, your roll gains the following additional effects:'
    - effect: |-
        - If the roll is a 1, you gain 1 additional piety but anger the gods! You take psychic damage equal to 1d6 + your level, which can't be reduced in any way.
        - If the roll is a 2, you gain 1 additional piety.
        - If the roll is a 3, you gain 2 additional piety and can activate a domain effect of your choice (see below).
    - effect: You lose any remaining piety at the end of the encounter.
    - effect: |-
        ##### Piety Outside of Combat

        Though you can't gain piety outside of combat, you can use your [heroic abilities](../../../rule/general/heroic-ability.md) and effects that cost piety without spending it. Whenever you use an ability or effect outside of combat that costs piety, you can't use that same ability or effect outside of combat again until you earn 1 or more [Victories](../../../rule/resource/victories.md) or finish a [respite](../../../rule/resource/respite.md).
    - effect: When you use an ability outside of combat that lets you spend unlimited piety on its effect, such as [Healing Grace](../../ability/conduit/level-1/healing-grace.md), you can use it as if you had spent an amount of piety equal to your [Victories](../../../rule/resource/victories.md).
level: "1"
name: Piety
scc: mcdm.heroes.v1/feature.conduit.level-1/piety
type: feature
---

Your deity grants you a [Heroic Resource](../../../rule/resource/heroic-resource.md) called piety, letting you heal and empower your allies, and unleash holy power upon your foes.

## Piety in Combat

At the start of a combat encounter or some other stressful situation tracked in [combat rounds](../../../rule/combat/combat-round.md) (as determined by the Director), you gain piety equal to your [Victories](../../../rule/resource/victories.md). At the start of each of your [turns](../../../rule/combat/turn.md) during combat, you gain 1d3 piety.

Additionally, you can gain more piety by praying to the gods—but beware! Doing so can easily draw their ire, as the gods hate to be annoyed. Before you roll to gain piety at the start of your [turn](../../../rule/combat/turn.md), you can pray (no action required). If you do, your roll gains the following additional effects:

- If the roll is a 1, you gain 1 additional piety but anger the gods! You take psychic damage equal to 1d6 + your level, which can't be reduced in any way.
- If the roll is a 2, you gain 1 additional piety.
- If the roll is a 3, you gain 2 additional piety and can activate a domain effect of your choice (see below).

You lose any remaining piety at the end of the encounter.

## Piety Outside of Combat

Though you can't gain piety outside of combat, you can use your [heroic abilities](../../../rule/general/heroic-ability.md) and effects that cost piety without spending it. Whenever you use an ability or effect outside of combat that costs piety, you can't use that same ability or effect outside of combat again until you earn 1 or more [Victories](../../../rule/resource/victories.md) or finish a [respite](../../../rule/resource/respite.md).

When you use an ability outside of combat that lets you spend unlimited piety on its effect, such as [Healing Grace](../../ability/conduit/level-1/healing-grace.md), you can use it as if you had spent an amount of piety equal to your [Victories](../../../rule/resource/victories.md).

## Domain Piety and Effects {data-scc="mcdm.heroes.v1/feature.conduit.level-1/domain-piety-and-effects"}

Your choice of domains provides you with two additional ways to earn piety during combat, as triggered by specific events. You might even have a single event trigger both your piety effects. For example, the Sun domain grants piety when a nearby creature takes fire or holy damage, while the War domain grants piety when a nearby creature takes damage of 10 + your level or higher. If you have both those domains and a nearby creature takes an appropriate amount of fire damage, you gain piety from both your domains.

Additionally, whenever you activate a domain effect by praying for piety, you can choose one of your domains and have that domain's prayer effect take effect immediately.

### Creation Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares uses an area ability.
- **Prayer Effect:** You summon the forces of creation and create a wall of stone within 10 squares whose [size](../../../rule/character/size.md) is 5 + your [Intuition](../../../rule/character/intuition.md) score. The wall lasts until the end of the encounter.

### Death Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares who isn't a minion is reduced to 0 [Stamina](../../../rule/health/stamina.md), or the first time in an encounter that a solo creature within 10 squares becomes [winded](../../../rule/health/winded.md).
- **Prayer Effect:** You inflict a deadly curse on up to two enemies within 10 squares of you. Each target takes corruption damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.

### Fate Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that an ally within 10 squares obtains a tier 3 outcome on a [power roll](../../../rule/dice/power-roll.md), or an enemy within 10 squares obtains a tier 1 outcome on a [power roll](../../../rule/dice/power-roll.md).
- **Prayer Effect:** You call on the forces of fate to create a reliable future. Choose a creature within 10 squares. That creature automatically obtains a tier 1 or tier 3 outcome (your choice) on their next [power roll](../../../rule/dice/power-roll.md) made before the end of the encounter.

### Knowledge Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that the Director spends Malice (see *Draw Steel: Monsters*).
- **Prayer Effect:** Choose up to five allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 1 [surge](../../../rule/resource/surge.md).

### Life Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that a creature within 10 squares regains [Stamina](../../../rule/health/stamina.md).
- **Prayer Effect:** Choose yourself or one ally within 10 squares. That character can spend a [Recovery](../../../rule/health/recoveries.md), can end one effect on them that is ended by a [saving throw](../../../rule/general/saving-throw.md) or that ends at the end of their [turn](../../../rule/combat/turn.md), or can stand up if they are [prone](../../../condition/prone.md). Alternatively, you or one ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.

### Love Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares uses the [Aid Attack](../../common/maneuvers/aid-attack.md) maneuver or an ability that targets an ally.
- **Prayer Effect:** Each ally within 10 squares of you gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to two times your [Intuition](../../../rule/character/intuition.md) score.

### Nature Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes acid, cold, fire, lightning, poison, or sonic damage.
- **Prayer Effect:** Vines whip up from the floor or ground within 10 squares, wrapping around a number of creatures equal to your [Intuition](../../../rule/character/intuition.md) score. You can [slide](../../../movement/forced-movement.md) each creature up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score. The vines then fade away.

### Protection Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that you or any ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md), or uses a [triggered action](../../../rule/combat/triggered-action.md) to reduce incoming damage or to impose a [bane](../../../rule/dice/bane.md) or double [bane](../../../rule/dice/bane.md) on an enemy's [power roll](../../../rule/dice/power-roll.md).
- **Prayer Effect:** One ally within 10 squares gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to four times your [Intuition](../../../rule/character/intuition.md) score.

### Storm Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares is [force moved](../../../movement/forced-movement.md).
- **Prayer Effect:** Each enemy in a 3 [cube](../../../rule/combat/cube.md) within 10 squares takes lightning damage equal to twice your [Intuition](../../../rule/character/intuition.md) score.

### Sun Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that an enemy within 10 squares takes fire or holy damage.
- **Prayer Effect:** One enemy within 10 squares takes fire damage equal to three times your [Intuition](../../../rule/character/intuition.md) score.

### Trickery Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes the [Aid Attack](../../common/maneuvers/aid-attack.md) or [Hide](../../common/maneuvers/hide.md) maneuver.
- **Prayer Effect:** You [slide](../../../movement/forced-movement.md) one creature within 10 squares of you up to a number of squares equal to 5 + your [conduit](../../../class/conduit.md) level.

### War Domain Piety and Effect

- **Piety:** You gain 2 piety the first time in an encounter that you or a creature within 10 squares takes damage greater than 10 + your level in a single [turn](../../../rule/combat/turn.md).
- **Prayer Effect:** Choose up to three allies within 10 squares of you, or choose yourself instead of one ally. Each target gains 2 [surges](../../../rule/resource/surge.md).
