## General knowledge

We all know that a game of rock paper scissor has a clear outcome. Rock beats scissor. Scissor beats paper. And paper beats rock.
If both players use the same symbol, it is a tie. And they need to play again. In wargames it is often that both sides loose. While in the original RPS game, a tie means the outcome is undecided.

It is RPS that makes a wargame more interesting. It comes down to knowledge about the opponents choice. If we know the enemy chooses rock, we will prepare paper. Thus the need for scouting is born.

In real life, scouts are used in order to see if your force is stronger. And sometimes if you have the right tools for the conflict ahead.

## Natural or Mechancial?

There is a clear difference in the type of RPS that a game designer wants to use for the game.

### Natural
Natural RPS emerges after designing a game. It can even come from synergies between different unit designs. There is no room for modifiers here.

A simple example is attack range. Can the rocket launcher outrange the target tower or not? Then, due to the long attack range, can it defeat the fast approaching unit before it reaches the rocket launcher, or not? The natural RPS that occurs here is simple:
Rocket launcher defeats tower. Tower defeats fast unit. Fast unit defeats rocket launcher. The first occurence of this natural RPS is in Dune2.

Another natural example would be dealing waaaay too much damage on a single weak target. And the cooldown makes it so that it needs a long time before it can target the next unit. While the high burst of damage is superb on enemy tanks, infantry have no trouble dealing with this. The first occurence of this natural RPS is in C&Ctd.

The third example is damage and armor. Where armor is subtracted from damage. Fast firing weapons with low damage suffer more from this effect than a slow one with high damage. The best example of this is in Starcraft, where marines try to defeat an ultralisk with plating.

### Mechanical
Mechanical RPS is added prior by the game designer. It is often done by adding modifiers to the weapon systems and body designs of objects. Damage, armor and propulsion are often tinkered with.

When we look back at the marines and the ultralisk. Know that the original concept comes from Warcraft 2. Where the mechanical RPS comes from having 2 damage types. One type of damage ignores armor. And the other type of damage gets the armor substracted from it.
In Warcraft 2, there is a minimal damage of 0 possible. But with Starcraft, this is 0.5. The addition of 0.5 as minimal damage is added by the game designer. And from this, a semi natural/mechanical RPS can emerge. No matter how much armor you use, the damage remains 0.5.

Starcraft adds one more mechanical RPS:
Concussive, Normal and Explosive.
Each has a percentage as factor for the target types of:
Small, Medium and Large.

Concussive deals 100% vs Small and only 25% to Large.
Explosive deals 100% vs Large, but only 50% to Small.
Normal deals 100% to all targets. And Medium is the weird one in the batch.

The C&C series have a lot of mechanical RPS. Weapons and propulsion are the 2 main ones.

## What are we going to do?

We want to have RPS to be as natural as possible. Or at least have our mechanical RPS to emerge from logic.

## Real life?
In real life, kinetic energy is based on mass and velocity. There is this exponential effect coming from velocity. As for plating, there is also an exponential effect coming from the thickness of this plating in how much kinetic energy they can receive. The tiers for the damage and armor represent these velocity and thickness effects.

## Natural RPS for bodies and weapons

We work with tiers, the attributes are:
- Armor Tier; At
- Damage Tier; Dt

We give a number that doubles as a basic cost for these tiers.
We pick $50 * At for the basic costs of the body.
We pick $50 * Dt for the basic costs of the weapon.
The costs are going to be added up.

If we have multiple weapon systems. An attribute for this can be the damage multiplier. It is simply multiple projectiles to consider.
- Damage multiplier; Dm

The tiers are simply 1, 2, 3 etc. Let's observe 5 examples:
A tier 1 unit with a weapon tier 1 would cost 50 + 50 = 100
A tier 3 unit with a weapon tier 3 would cost 150 + 150 = 300
A tier 9 unit with a weapon tier 9 would cost 450 + 450 = 900
A tier 1 unit with a weapon tier 5 would cost 50 + 250 = 300
A tier 6 unit with 6 weapons of tier 1 would cost 300 + 6*50 = 600

How much damage would be dealt?
We take the squared number of the tiers and compare:
- At² = Armor value; Av
- Dt² = Damage value; Dv
The lowest value is the actual damage.
- Min(Av, Dv) = Real damage; Rd
As for health, this will be a multiple of 10 of the Av:
- 10*Av = Hit points; Hp

In case of a tier 4 unit. The Av and Dv are 16.
The first 10 squared numbers are:
1, 4, 9, 16, 25, 36, 49, 64, 81, 100.

Let's observe the 5 examples in terms of Armor value, Hp and Damage value:
A tier 1 unit with a weapon tier 1: 1, 10, 1
A tier 3 unit with a weapon tier 3: 9, 90, 9
A tier 9 unit with a weapon tier 9: 81, 810, 81
A tier 1 unit with a weapon tier 5: 1, 10, 25
A tier 6 unit with 6 weapons of tier 1: 36, 360, 6*1

Since we only want to see the RPS effect comming from the comparison. Let's remodel for fair prices. For this, we only multiply the Hp and Dm, so that each example costs the same.

A: A tier 1 unit with a weapon tier 1: 1, 90, 9*1
B: A tier 3 unit with a weapon tier 3: 9, 270, 3*9
C: A tier 9 unit with a weapon tier 9: 81, 810, 81
D: A tier 1 unit with a weapon tier 5: 1, 30, 3*25
E: A tier 6 unit with 6 weapons of tier 1: 36, 540, 9*1

Let's pit them and see what kind of RPS we get:
A vs B
1 Dv vs 9 Av => 1 Rd * 9 = 9
270 / 9 = 30
9 Dv vs 1 Av => 1 Rd * 3 = 3
90 / 3 = 30
We have a 1:1 ratio for A vs B

A vs C
1 Dv vs 81 Av => 1 Rd * 9 = 9
810 / 9 = 90
81 Dv vs 1 Av => 1 Rd * 1 = 1
90 / 1 = 90
We have a 1:1 ratio for A vs C

Suffice to say that we also have this 1:1 ratio between B vs C.

Now for D
D vs C
25 Dv vs 81 Av => 25 Rd * 3 = 75
810 / 75 = 10.8
81 Dv vs 1 Av => 1 Rd * 1 = 1
30 / 1 = 30
We now have a 2.8:1 ratio for D vs C
This D unit wins over C

What about C vs E?
C vs E
1 Dv vs 81 Av => 1 Rd * 9 = 9
810 / 9 = 90
81 Dv vs 36 Av => 36 Rd * 1 = 36
540 / 36 = 15
The ratio is 6:1 for C vs E
C is very powerfull against E

You can check for yourself that E is very good against A. And even somewhat against B.
D is somewhat good against B as well. But D vs E comes very close.

## Natural RPS for armor and piercing weapons

The same ordeal is done again. But this time we go a slightly different route.

This time the attributes are:
- Armor; A
- Piercing damage; Pd
We don't take a squared number of these.
But instead take the square root of the total % for the costs.

For starters, by default. All have 0 Armor.
And this 0 A means 100% or 1. It is comparable with tier 1.
All have 0 Piercing damage. And this 0 Pd too means 100% or 1.

An A or Pd of 300 is comparable with 400%. Or 4.
The square root of 4 is 2. Thus 2 is the tier. And this is the costs factor.

The body of an unit with At=2 and A=0 costs the same as the body of an unit with At=1 and A=300.
The same goes for a weapon. Dt=2 and Pd=0 costs the same as Dt=1 and Pd=300.

How does the RPS work?
This time, we divide the Piercing damage with the armor:
- Pd/A = Real damage modifier; Rdm
If it is more than 1. We pick 1 as modifier for Rd.
If it is less than 1. We use the result as modifier for Rd.

Let's observe 4 body examples that cost the same, thus Hp is modified:
A: At=1, Av=1, A=0,    $50, Hp=40
B: At=2, Av=4, A=0,   $100, Hp=80
C: At=1, Av=1, A=300, $100, Hp=20
D: At=2, Av=4, A=300, $200, Hp=40

Then we have 4 weapon examples that also cost the same, this time Dm is modified:
a: Dt=1, Dv=1, Pd=0,    $50, Dm=4
b: Dt=2, Dv=4, Pd=0,   $100, Dm=2
c: Dt=1, Dv=1, Pd=300, $100, Dm=2
d: Dt=2, Dv=4, Pd=300, $200, Dm=1

a vs A needs 10 shots
b vs B needs 10 shots because Hp=80 / Rd=2*4=8 = 10
c vs C needs 10 shots and d vs D needs 10 shots

When do we need more shots?
Lets pit a vs D. 
Dv=1, Pd=0 and Dm=4. But Av=4 and A=300.
We compare Dv with Av and the lowest number is 1 for Rd.
We divide Pd by A and get 100%/400%=0.25 for Rdm.
Dm=4, thus the end result is just 1 damage.
40/1=40 shots. That is 4 times more.

b doesn't have a lower Rd vs D.
And c doesn't have a lower Rdm vs D.
They need only 20 shots.
