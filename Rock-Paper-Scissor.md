## General knowledge

We all know that a game of Rock, Paper, Scissors has a clear outcome. Rock beats scissors, scissors beats paper, and paper beats rock.
If both players use the same symbol, it is a tie and they need to play again. In wargames it is often that both sides loose while in the original RPS game, a tie means the outcome is undecided.

It is RPS that makes a wargame more interesting. It comes down to knowledge about the opponents choice. If we know the enemy chooses rock, we will prepare paper, thus the need for scouting is born.

In real life, scouts are used in order to see if your force is stronger and if you have the right tools for the conflict ahead.

## Natural or Mechanical?

There is a clear difference in the type of RPS that a game designer wants to use for the game.

### Natural
Natural RPS emerges after designing a game. It can even come from synergies between different unit designs. There is no room for modifiers here.

A simple example is attack range. Can the rocket launcher outrange the target tower or not? Then, due to the long attack range, can it defeat the fast approaching unit before it reaches the rocket launcher, or not? The natural RPS that occurs here is simple:
Rocket launcher defeats tower. Tower defeats fast unit. Fast unit defeats rocket launcher. The first occurrence of this natural RPS is in Dune2.

Another natural example would be dealing waaaay too much damage on a single weak target. And the cooldown makes it so that it needs a long time before it can target the next unit. While the high burst of damage is superb on enemy tanks, infantry have no trouble dealing with this. The first occurrence of this natural RPS is in C&Ctd.

The third example is damage and armor, where armor is subtracted from damage. Fast firing weapons with low damage suffer more from this effect than a slow one with high damage. The best example of this is in StarCraft, where marines try to defeat an ultralisk with plating.

### Mechanical
Mechanical RPS is added prior by the game designer. It is often done by adding modifiers to the weapon systems and body designs of objects. Damage, armor and propulsion are often tinkered with.

When we look back at the marines and the ultralisk: Know that the original concept comes from Warcraft 2, where the mechanical RPS comes from having 2 damage types. One type of damage ignores armor, the other type of damage gets the armor subtracted from it.
In Warcraft 2, there is a minimal damage of 0 possible, but with StarCraft this is 0.5. The addition of 0.5 as minimal damage is added by the game designer. And from this, a semi natural/mechanical RPS can emerge. No matter how much armor you use, the damage remains 0.5.

StarCraft adds one more mechanical RPS: _Concussive_, _Normal_ and _Explosive_.\
Each has a percentage as factor for the target types of: _Small_, _Medium_ and _Large_.

_Concussive_ deals 100% vs _Small_ and only 25% to _Large_.\
_Explosive_ deals 100% vs _Large_, but only 50% to _Small_.\
_Normal_ deals 100% to all targets. And _Medium_ is the weird one in the batch.

The C&C series have a lot of mechanical RPS. Weapons and propulsion are the 2 main ones.

## What are we going to do?

We want to have RPS to be as natural as possible. Or at least have our mechanical RPS emerge from logic. The logic here is the result of a natural RPS comming from the numbers. And we build a table as if it is a mechanical RPS.

## Real life?
In real life, kinetic energy is based on mass and velocity. There is this exponential effect coming from velocity. As for plating, there is also an exponential effect coming from the thickness of this plating in how much kinetic energy they can receive. Once there is enough damage, the armor breaks and the target is destroyed. The instant destruction can be considered to be 1 hit point. As for too much damage. Clearly this results in that same 1 hit point. If there is not enough damage, the armor will slowly decline in effectivness.

We work with tiers for the damage and armor. These represent these velocity and thickness effects.

## Natural RPS for bodies and weapons
### Definitions 

We work with several variables. While we use numbers, the player will often see names instead:
- Armor Tier; Infantry, Tanks etc.
- Damage Tier; Rifle, Cannon etc.
- Armor Value; not shown to the players.
- Damage Value; not shown to the players.
- Damage Multiplier; for most players known as the Rate of Fire. By default, this is 1.
- Real Damage; in relative percentages, shown to the players in the form of a table.
- Costs; different types or resources for any object in the game.
- Attributes; Unit/Structure, Organic/Mechanic, Ground(not mentioned)/Air. These are the only true mechanical RPS in the game.