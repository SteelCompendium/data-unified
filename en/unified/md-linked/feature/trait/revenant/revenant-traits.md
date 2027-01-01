---
ancestry: revenant
effects:
    - effect: '[Revenant](../../../ancestry/revenant.md) heroes have access to the following traits.'
    - effect: |-
        #### Purchased Revenant Traits

        You have 2 ancestry points to spend on the following traits, or 3 ancestry points if your [size](../../../rule/character/size.md) is 1S. (*Quick Build:* [Bloodless](bloodless.md), plus [Undead Influence](undead-influence.md) if [size](../../../rule/character/size.md) 1S.)
name: Revenant Traits
scc: mcdm.heroes.v1/feature.trait.revenant/revenant-traits
type: trait
---

[Revenant](../../../ancestry/revenant.md) heroes have access to the following traits.

## Signature Trait: Former Life {data-scc="mcdm.heroes.v1/feature.trait.revenant/former-life"}

Choose the ancestry you were before you died. Your [size](../../../rule/character/size.md) is that ancestry's [size](../../../rule/character/size.md) and your [speed](../../../rule/character/speed.md) is 5. Unless you select one of the Previous Life traits (see below), you don't receive any other ancestral traits from your original ancestry.

## Signature Trait: Tough But Withered {data-scc="mcdm.heroes.v1/feature.trait.revenant/tough-but-withered"}

Your undead body grants you immunity to cold, corruption, lightning, and poison damage equal to your level, but you have fire weakness 5. You can't suffocate, and you don't need to eat or drink to stay alive.

Additionally, when your [Stamina](../../../rule/health/stamina.md) reaches the negative of your [winded](../../../rule/health/winded.md) value, you become inert instead of [dying](../../../rule/health/dying.md). You fall [prone](../../../condition/prone.md) and can't stand. You continue to observe your surroundings, but you can't speak, take main actions, maneuvers, move actions, or [triggered actions](../../../rule/combat/triggered-action.md). While inert this way, if you take any fire damage, your body is destroyed and you die. Otherwise, after 12 hours, you regain [Stamina](../../../rule/health/stamina.md) equal to your [recovery value](../../../rule/health/recoveries.md).

## Purchased Revenant Traits

You have 2 ancestry points to spend on the following traits, or 3 ancestry points if your [size](../../../rule/character/size.md) is 1S. (*Quick Build:* [Bloodless](bloodless.md), plus [Undead Influence](undead-influence.md) if [size](../../../rule/character/size.md) 1S.)

### Bloodless {data-scc="mcdm.heroes.v1/feature.trait.revenant/bloodless" data-cost="2 Points"}

For you, an open wound is indistinguishable from a scratch. You can't be made [bleeding](../../../condition/bleeding.md) even while [dying](../../../rule/health/dying.md).

### Previous Life: 1 Point {data-scc="mcdm.heroes.v1/feature.trait.revenant/previous-life-1-point" data-cost="1 Point"}

You select a purchased trait that costs 1 ancestry point from your previous ancestry. You can take this trait multiple times, selecting a different 1 point trait from your previous ancestry each time.

### Previous Life: 2 Points {data-scc="mcdm.heroes.v1/feature.trait.revenant/previous-life-2-points" data-cost="2 Points"}

You select a purchased trait that costs 2 ancestry points from your previous ancestry.

### Undead Influence {data-scc="mcdm.heroes.v1/feature.trait.revenant/undead-influence" data-cost="1 Point"}

Your [supernatural](../../../rule/general/supernatural.md) gifts allow you to influence other undead. You gain an [edge](../../../rule/dice/edge.md) on [Reason](../../../rule/character/reason.md), [Intuition](../../../rule/character/intuition.md), and [Presence](../../../rule/character/presence.md) [tests](../../../rule/test/test.md) made to interact with undead creatures.

### Vengeance Mark {data-scc="mcdm.heroes.v1/feature.trait.revenant/vengeance-mark" data-cost="2 Points"}

As a maneuver, you place a magic sigil on a creature within 10 squares. When you place a sigil, you decide where it appears on the creature's body, and whether the sigil is visible to only you or to all creatures.

You always know the direction to the exact location of a creature who bears one of your sigils and is on the same world. You can have a number of active sigils equal to your level, and can remove a sigil from a creature at will (no action required). If you already have the maximum number of sigils activated and you place a new one, your oldest sigil disappears with no other effect.

Additionally, you have the following [signature ability](../../../rule/combat/signature-ability.md). [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will.

#### Detonate Sigil {data-scc="mcdm.heroes.v1/feature.ability.revenant/detonate-sigil" data-subtype="signature"}

*A magic sigil you placed on a creature explodes with energy.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |                        **Main action** |
|---------------------------|---------------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**          | **🎯 One creature bearing your sigil** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md), [Intuition](../../../rule/character/intuition.md), or [Presence](../../../rule/character/presence.md):**

- **≤11:** 3 + R, I, or P damage; [slide](../../../movement/forced-movement.md) 1
- **12-16:** 5 + R, I, or P damage; [slide](../../../movement/forced-movement.md) 2
- **17+:** 7 + R, I, or P damage; [slide](../../../movement/forced-movement.md) 3

**Effect:** The sigil disappears from the creature.
