---
ancestry: time-raider
effects:
    - effect: '[Time raider](../../../ancestry/time-raider.md) heroes have access to the following traits.'
    - effect: |-
        #### Purchased Time Raider Traits

        You have 3 ancestry points to spend on the following traits. (*Quick Build:* [Beyondsight](beyondsight.md), [Psionic Gift](psionic-gift.md) with [Psionic Bolt](../../ability/time-raider/psionic-bolt.md).)
name: Time Raider Traits
scc: mcdm.heroes.v1/feature.trait.time-raider/time-raider-traits
type: trait
---

[Time raider](../../../ancestry/time-raider.md) heroes have access to the following traits.

## Signature Trait: Psychic Scar {data-scc="mcdm.heroes.v1/feature.trait.time-raider/psychic-scar"}

Your mind is a formidable layer of defense. You have psychic immunity equal to your level.

## Purchased Time Raider Traits

You have 3 ancestry points to spend on the following traits. (*Quick Build:* [Beyondsight](beyondsight.md), [Psionic Gift](psionic-gift.md) with [Psionic Bolt](../../ability/time-raider/psionic-bolt.md).)

### Beyondsight {data-scc="mcdm.heroes.v1/feature.trait.time-raider/beyondsight" data-cost="1 Point"}

As a maneuver, you can adjust your vision to allow you to see through mundane obstructions that are 1 square thick or less. While your vision is adjusted this way, you can't see the area within 1 square of you and you don't have [line of effect](../../../rule/combat/line-of-effect.md) to any creature or object in that area. You can restore your usual vision as a maneuver.

### Foresight {data-scc="mcdm.heroes.v1/feature.trait.time-raider/foresight" data-cost="1 Point"}

Your senses extend past mundane obscuration and the veil of the future alike. You automatically know the location of any creature with [concealment](../../../rule/combat/concealment.md) who isn't hidden from you within 20, and you negate the usual [bane](../../../rule/dice/bane.md) on [strikes](../../../rule/combat/strike.md) against such creatures. Additionally, whenever you are targeted by a [strike](../../../rule/combat/strike.md), you can use a [triggered action](../../../rule/combat/triggered-action.md) to impose a [bane](../../../rule/dice/bane.md) on the [power roll](../../../rule/dice/power-roll.md).

### Four-Armed Athletics {data-scc="mcdm.heroes.v1/feature.trait.time-raider/four-armed-athletics" data-cost="1 Point"}

Your unique physiology enhances your movement. You gain an [edge](../../../rule/dice/edge.md) on [tests](../../../rule/test/test.md) that use the [Climb](../../../skill/exploration/climb.md), [Gymnastics](../../../skill/exploration/gymnastics.md), or [Swim](../../../skill/exploration/swim.md) skills when you can use all your arms in the attempt.

### Four-Armed Martial Arts {data-scc="mcdm.heroes.v1/feature.trait.time-raider/four-armed-martial-arts" data-cost="2 Points"}

Your multiple arms let you take on multiple tasks at the same time. Whenever you use the [Grab](../../common/maneuvers/grab.md) or [Knockback](../../common/maneuvers/knockback.md) maneuver against an [adjacent](../../../rule/combat/adjacent.md) creature, you can target one additional [adjacent](../../../rule/combat/adjacent.md) creature, using the same [power roll](../../../rule/dice/power-roll.md) for both targets. Additionally, you can have up to two creatures [grabbed](../../../condition/grabbed.md) at a time.

### Psionic Gift {data-scc="mcdm.heroes.v1/feature.trait.time-raider/psionic-gift" data-cost="2 Points"}

Choose one [signature ability](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will.

#### Concussive Slam {data-scc="mcdm.heroes.v1/feature.ability.time-raider/concussive-slam" data-subtype="signature"}

*You slam an invisible force down upon the target.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  | Main action                   |
|------------------------------|-------------------------------|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**             | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md), [Intuition](../../../rule/character/intuition.md), or [Presence](../../../rule/character/presence.md):**

- **≤11:** 2 + R, I, or P damage;
- **12-16:** 5 + R, I, or P damage; [push](../../../movement/forced-movement.md) 1
- **17+:** 7 + R, I, or P damage; [push](../../../movement/forced-movement.md) 2; M < STRONG, [prone](../../../condition/prone.md)

#### Psionic Bolt {data-scc="mcdm.heroes.v1/feature.ability.time-raider/psionic-bolt" data-subtype="signature"}

*You shoot forth a purple beam of psychic force that moves your target.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  | Main action                   |
|------------------------------|-------------------------------|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**             | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md), [Intuition](../../../rule/character/intuition.md), or [Presence](../../../rule/character/presence.md):**

- **≤11:** 2 + R, I, or P psychic damage; [slide](../../../movement/forced-movement.md) 1
- **12-16:** 5 + R, I, or P psychic damage; [slide](../../../movement/forced-movement.md) 2
- **17+:** 7 + R, I, or P psychic damage; [slide](../../../movement/forced-movement.md) 3

#### Minor Acceleration {data-scc="mcdm.heroes.v1/feature.ability.time-raider/minor-acceleration" data-subtype="signature"}

*You fill yourself or an ally with a burst of speed.*

| **Psionic, [Melee](../../../rule/combat/melee.md)** | Maneuver               |
|-------------------|------------------------|
| **📏 [Melee](../../../rule/combat/melee.md) 1**    | **🎯 Self or one ally** |

**Effect:** The target gains a [bonus](../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../rule/character/speed.md) equal to your [Reason](../../../rule/character/reason.md), [Intuition](../../../rule/character/intuition.md), or [Presence](../../../rule/character/presence.md) score (your choice) until the start of your next [turn](../../../rule/combat/turn.md).

### Unstoppable Mind {data-scc="mcdm.heroes.v1/feature.trait.time-raider/unstoppable-mind" data-cost="2 Points"}

Your mind allows you to maintain your focus in any situation. You can't be made [dazed](../../../condition/dazed.md).
