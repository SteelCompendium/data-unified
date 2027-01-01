---
file_basename: creature-free-strike
file_dpath: rule/monster
item_id: creature-free-strike
item_name: Creature Free Strikes
name: Creature Free Strikes
scc: mcdm.monsters.v1/rule.monster/creature-free-strike
source: mcdm.monsters.v1
type: rule
---

When a Director-controlled creature makes a [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike) (see Chapter 10: [Combat](scc.v1:mcdm.heroes.v1/chapter/combat) in *Draw Steel: Heroes*), they don't roll. Instead, their stat block notes a Free Strike value representing the amount of damage they deal with either of the following:

- A melee free strike with a distance of melee 1 or the melee distance of the creature's [signature ability](scc.v1:mcdm.heroes.v1/rule.combat/signature-ability) (see below), whichever is higher.
- A ranged free strike with a distance of 5 or the ranged distance of the creature's [signature ability](scc.v1:mcdm.heroes.v1/rule.combat/signature-ability), whichever is higher.

A creature's free strike has the [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike) keyword, as well as the Magic, Psionic, or Weapon keywords if those keywords are found in the creature's signature ability. Additionally, if the creature's signature ability deals damage of a specific [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type), the free strike also uses that damage type. If the creature's signature ability deals more than one type of damage, you decide which [damage type](scc.v1:mcdm.heroes.v1/rule.damage/damage-type) the creature's free strike uses when the strike is made.

Creature free strikes are a static number for two reasons. First, it keeps gameplay fast. You don't have to stop play to roll dice, and there's no chance of a creature rolling a [critical hit](scc.v1:mcdm.heroes.v1/rule.combat/critical-hit) and bogging things down further when it isn't their turn. Second, by keeping these static values relatively low, heroes are encouraged to take more risks when it really counts, even if that might result in them taking damage from a free strike.

##### Creature Opportunity Attacks

Even though a Director-controlled creature doesn't have to roll when they make a free strike, if that creature takes a [bane](scc.v1:mcdm.heroes.v1/rule.dice/bane) on [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against a target, they can't make an [opportunity attack](scc.v1:mcdm.heroes.v1/rule.combat/opportunity-attack) against that target.

> **Stat Block Self-Reference**
> 
> Whenever a creature's stat block talks about enemies or allies, it refers to enemies or allies of that creature by default. (Chapter 5: [Classes](scc.v1:mcdm.heroes.v1/chapter/classes) of *Draw Steel: Heroes* talks about enemies and allies.) Likewise, if a stat block refers to a [target](scc.v1:mcdm.heroes.v1/rule.combat/target) "within x squares," that always means "within x squares of this creature" unless additional text says otherwise.
