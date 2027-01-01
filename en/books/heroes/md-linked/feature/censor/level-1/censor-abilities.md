---
class: censor
effects:
    - effect: You use a blend of martial techniques and divine magic to attack your foes and defend your allies.
    - effect: |-
        ##### Signature Ability

        Choose one [signature ability](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Your Allies Cannot Save You](../../ability/censor/level-1/your-allies-cannot-save-you.md)!)
    - effect: |-
        ##### Heroic Abilities

        You call upon a number of [heroic abilities](../../../rule/general/heroic-ability.md), all of them bound to your wrath.
    - effect: |-
        ###### 3-Wrath Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 wrath to use. (*Quick Build:* [The Gods Punish and Defend](../../ability/censor/level-1/the-gods-punish-and-defend.md).)
    - effect: |-
        ###### 5-Wrath Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 wrath to use. (*Quick Build:* [Purifying Fire](../../ability/censor/level-1/purifying-fire.md).)
level: "1"
name: Censor Abilities
scc: mcdm.heroes.v1/feature.censor.level-1/censor-abilities
type: feature
---

You use a blend of martial techniques and divine magic to attack your foes and defend your allies.

## Signature Ability

Choose one [signature ability](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Your Allies Cannot Save You](../../ability/censor/level-1/your-allies-cannot-save-you.md)!)

### Back Blasphemer! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/back-blasphemer" data-subtype="signature"}


*You channel power through your weapon to repel foes.*

| **Area, Magic, [Melee](../../../rule/combat/melee.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------|------------------------------:|
| **📏 2 [cube](../../../rule/combat/cube.md) within 1**         | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 2 holy damage; [push](../../../movement/forced-movement.md) 1
- **12-16:** 4 holy damage; [push](../../../movement/forced-movement.md) 2
- **17+:** 6 holy damage; [push](../../../movement/forced-movement.md) 3

### Every Step... Death! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/every-step-death" data-subtype="signature"}


*You show your foe a glimpse of their fate after death.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**          |           **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 5 + P psychic damage
- **12-16:** 7 + P psychic damage
- **17+:** 10 + P psychic damage

**Effect:** Each time the target willingly moves before the end of your next [turn](../../../rule/combat/turn.md), they take 1 psychic damage for each square they move.

### Halt Miscreant! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/halt-miscreant" data-subtype="signature"}


*You infuse your weapon with holy magic that makes it difficult for your foe to get away.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**             | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 2 + M holy damage; P < WEAK, [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 5 + M holy damage; P < AVERAGE, [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 7 + M holy damage; P < STRONG, [slowed](../../../condition/slowed.md) (save ends)

### Your Allies Cannot Save You! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/your-allies-cannot-save-you" data-subtype="signature"}


*Your magic [strike](../../../rule/combat/strike.md) turns your foe's guilt into a burst of holy power.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**             | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M holy damage
- **12-16:** 5 + M holy damage
- **17+:** 8 + M holy damage

**Effect:** Each enemy [adjacent](../../../rule/combat/adjacent.md) to the target is [pushed](../../../movement/forced-movement.md) away from the target up to a number of squares equal to your [Presence](../../../rule/character/presence.md) score.

## Heroic Abilities

You call upon a number of [heroic abilities](../../../rule/general/heroic-ability.md), all of them bound to your wrath.

### 3-Wrath Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 wrath to use. (*Quick Build:* [The Gods Punish and Defend](../../ability/censor/level-1/the-gods-punish-and-defend.md).)

### Behold a Shield of Faith! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/behold-a-shield-of-faith" data-cost="3 Wrath"}


*A mighty blow turns your foe's vitality into a holy light that envelops you and an ally, discouraging enemies who might attack you.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**             | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M holy damage
- **12-16:** 6 + M holy damage
- **17+:** 9 + M holy damage

**Effect:** Until the start of your next [turn](../../../rule/combat/turn.md), enemies take a [bane](../../../rule/dice/bane.md) on [ability rolls](../../../rule/dice/ability-roll.md) made against you or any ally [adjacent](../../../rule/combat/adjacent.md) to you.

### Driving Assault {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/driving-assault" data-cost="3 Wrath"}


*As you force your enemy back with your weapon, you use your faith to stay close.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**             | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage; [push](../../../movement/forced-movement.md) 1
- **12-16:** 6 + M damage; [push](../../../movement/forced-movement.md) 3
- **17+:** 9 + M damage; [push](../../../movement/forced-movement.md) 5

**Effect:** You can [shift](../../../movement/shifting.md) up to your [speed](../../../rule/character/speed.md) in a straight line toward the target after [pushing](../../../movement/forced-movement.md) them.

### The Gods Punish and Defend {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/the-gods-punish-and-defend" data-cost="3 Wrath"}


*You channel holy energy to smite a foe and heal an ally.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                   | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 5 + M holy damage
- **12-16:** 8 + M holy damage
- **17+:** 11 + M holy damage

**Effect:** You can spend a [Recovery](../../../rule/health/recoveries.md) to allow yourself or one ally within 10 squares to regain [Stamina](../../../rule/health/stamina.md) equal to your [recovery value](../../../rule/health/recoveries.md).

### Repent! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/repent" data-cost="3 Wrath"}


*You conjure memories of their sins to harry your foes.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |    **[Main action](../../../rule/combat/turn.md)**  |
|----------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 5 + P holy damage; I < WEAK, [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** 8 + P holy damage; I < AVERAGE, [dazed](../../../condition/dazed.md) (save ends)
- **17+:** 11 + P holy damage; I < STRONG, [dazed](../../../condition/dazed.md) (save ends)

### 5-Wrath Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 wrath to use. (*Quick Build:* [Purifying Fire](../../ability/censor/level-1/purifying-fire.md).)

### Arrest {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/arrest" data-cost="5 Wrath"}


*"I got you, you son of a bitch."*

| **Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                   |           **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 6 + M holy damage; [grabbed](../../../condition/grabbed.md)
- **12-16:** 9 + M holy damage; [grabbed](../../../condition/grabbed.md)
- **17+:** 13 + M holy damage; [grabbed](../../../condition/grabbed.md)

**Effect:** If the target makes a [strike](../../../rule/combat/strike.md) against a creature while [grabbed](../../../condition/grabbed.md) this way, you can spend 3 wrath to deal holy damage to them equal to your [Presence](../../../rule/character/presence.md) score, then change the target of the [strike](../../../rule/combat/strike.md) to another target within the [strike](../../../rule/combat/strike.md)'s [distance](../../../rule/combat/distance.md).

### Behold the Face of Justice! {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/behold-the-face-of-justice" data-cost="5 Wrath"}


*You attack a foe and your enemies behold a vision of the true nature of your resolve.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon**  |               **[Main action](../../../rule/combat/turn.md)** |
|-------------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**                |           **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M holy damage; if the target has P < WEAK, each enemy within 2 squares of them is [frightened](../../../condition/frightened.md) of you (save ends)
- **12-16:** 5 + M holy damage; if the target has P < AVERAGE, each enemy within 2 squares of them is [frightened](../../../condition/frightened.md) of you (save ends)
- **17+:** 8 + M holy damage; if the target has P < STRONG, each enemy within 2 squares of them is [frightened](../../../condition/frightened.md) of you (save ends)

**Effect:** Each enemy [frightened](../../../condition/frightened.md) this way is [pushed](../../../movement/forced-movement.md) up to 2 squares away from the target and takes psychic damage equal to your [Presence](../../../rule/character/presence.md) score.

### Censored {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/censored" data-cost="5 Wrath"}


*Judged and sentenced.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**             |           **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 2 + M holy damage
- **12-16:** 3 + M holy damage
- **17+:** 5 + M holy damage

**Effect:** When a target who is not a leader or solo creature is made [winded](../../../rule/health/winded.md) by this ability, they are reduced to 0 [Stamina](../../../rule/health/stamina.md).

### Purifying Fire {data-scc="mcdm.heroes.v1/feature.ability.censor.level-1/purifying-fire" data-cost="5 Wrath"}


*The gods judge, fire cleanses.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon**  |               **[Main action](../../../rule/combat/turn.md)** |
|-------------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**                |           **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 5 + M holy damage; M < WEAK, the target has fire weakness 3 (save ends)
- **12-16:** 9 + M holy damage; M < AVERAGE, the target has fire weakness 5 (save ends)
- **17+:** 12 + M holy damage; M < STRONG, the target has fire weakness 7 (save ends)

**Effect:** While the target has fire weakness from this ability, you can choose to have your abilities deal fire damage to the target instead of holy damage.
