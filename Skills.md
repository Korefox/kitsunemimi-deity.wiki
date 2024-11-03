# [S] Firebolt

## Description

A kitsunemimi can emit fire from its tail, known as "kitsune-bi". A ranged offensive spell used to damage and burn enemies.

## Details

- Requires 1 tail to activate.
- Damage calculation is: (Damage Multiplier \* (Int / 50))

## Stat Table

| Rank                    | F   | E   | D   | C   | B   | A   | S   | SS  | SSS | X   |
| ----------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Additional Mana         | 0   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 3   | 5   |
| Additional Mana (Total) | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 10  | 15  |
| Burn Duration (Seconds) | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  |
| Damage Multiplier       | 1   | 1   | 1.5 | 1.5 | 2   | 2   | 3   | 3   | 4   | 5   |
| Mana Cost               | 10  | 10  | 20  | 20  | 30  | 30  | 40  | 40  | 50  | 50  |
| Range                   | 4   | 4   | 5   | 5   | 6   | 6   | 7   | 7   | 8   | 10  |

## Empower

You can further enhance this skill by using additional tails.

### Lv1 - Maleficant Flame

Your tails are ready to help you in your time of need.

- Requires 2 additional tails. (3 total)
- Enemies struck are also withered for the burn duration.

### Lv2 - Maleficant Flare

Your tails glow intensely. A sudden blast of heat emits from your body, burning all nearby enemies.

- Requires 7 additional tails. (8 total)
- All nearby entities take damage, are lit on fire, and are withered for the burn duration.
- Radius is same as firebolt's Range value.
- Triple mana cost.
- `Warning:` Can light nearby plants and trees on fire.

---

# [S] Icy Wind

## Description

A chilly breeze is felt around you. Your mana protects you from the lingering effects, but what about everyone else?

## Details

- Requires 3 tails to activate.
- Everyone inside the chilled area consume 3 mana per second.
- If mana cannot be consumed, debuffs will be inflicted instead.
- Inflicted debuffs last 5 seconds.

## Stat Table

| Rank                     | F   | E   | D   | C   | B   | A   | S   | SS  | SSS | X   |
| ------------------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Duration                 | 3   | 3   | 4   | 4   | 5   | 5   | 6   | 7   | 8   | 10  |
| Initial Mana Cost        | 50  | 50  | 60  | 60  | 70  | 70  | 80  | 80  | 90  | 100 |
| Mana Loss (per second)\* | 3   | 3   | 3   | 3   | 3   | 3   | 3   | 3   | 3   | 3   |
| Range                    | 5   | 5   | 5   | 6   | 6   | 7   | 7   | 8   | 8   | 12  |
| Slowness Debuff\*\*      | I   | I   | I   | I   | I   | II  | II  | II  | II  | III |

> \* Mana is only lost while in range of the skill.  
> \* Slowness debuff is only applied if entities do not have mana.

## Empower

### Lv1 - Icy Bind

Your ability to manipulate the cold improves. Snow and ice pile around the targets in an attempt to halt their movement.

- Requires 2 additional tails (5 total)
- 33% chance per level of slow debuff inflicted to freeze certain enemies in place for 5 seconds when casting the skill. (Rank X = 99% chance.)

### Lv2 - Polar Vortex

Spawns a violent storm that pulls entities toward the center. During the storm's duration, all entities take damage and are slowed.

- Requires 5 additional tails. (8 total)
- The area is chilled to a greater degree, mana loss is tripled.
- All entities without mana are pulled toward the center of the vortex for the duration of the skill.
- `Warning:` Spawns snow powder on top of certain blocks within the area of the vortex.
- `Warning:` You may end up trapping yourself if you run out of mana.

# [S] Mana Break

## Description

The fundamental understanding of other's mana is important. Target weak points in other's mana and bypass the mana protection of others.

## Details

- Requires 3 tails to activate.
- Each attack consumes mana equal to the amount of damage dealt.

## Stat Table

| Rank                  | F     | E     | D     | C     | B     | A     | S     | SS    | SSS   | X     |
| --------------------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| True Damage Ratio\*   | 5 : 1 | 5 : 1 | 5 : 1 | 4 : 1 | 4 : 1 | 4 : 1 | 3 : 1 | 3 : 1 | 3 : 1 | 2 : 1 |
| Damage Multiplier\*\* | 1.0   | 1.1   | 1.2   | 1.3   | 1.4   | 1.5   | 1.6   | 1.7   | 1.8   | 2.0   |

> \* Example: Rank F, For every 5 damage dealt to an enemy's mana shield, 1 damage is dealt to their actual health.  
> \*\* Example: Rank X, For every 1 damage you deal to an enemy's mana shield, it is multiplied by 2.

## Empower

You can further enhance this skill by using additional tails.

### Lv1 - Corrode Mana

- Requires 1 additional tail. (4 total with this skill active).
- Inflict the target with a debuff that drains their mana by 10 points per second for 30 seconds.

### Lv2 - Corrode All

- Requires 6 additional tails. (9 total with this skill active).
- Continuously disperse and corrode all mana in the area. Including your own. Lose 100 mana per second. Warning: Destroys Most plant life.

### Lv3 - Atomic Destruction

- Requires 9 additional tails. (12 total with this skill active).
- Range 20 blocks.
- Damages all NPCs in the area by 2 health per second.
- Your body cannot absorb or manage its own mana. All other skills are disabled so long as Atomic Reign is active in the area.
- Persistent Nausea II debuff applied to all nearby characters. (Duration: 2 minutes.)
- `Warning:` Prolonged exposure corrodes your physical body. Max heart loss 1 every minute. (Max hearts may be restored by leaving the area and meditating. 1 heart per minute.)
- `Warning:` May cause anything living to distort.
- `Warning:` Rapid hunger loss. Any characters who have the capacity for mana are forced into a state of persistent starvation. (10 points a second.)

---

# [S] Mana shield

## Description

Creates a powerful protective field using the power of mana in order to defend against enemy attacks. It is effective against both physical attacks and magic attacks. The more understanding you have in using mana, the less mana you will use to defend.

## Details

- Requires 2 tails in order to activate.
- Consumes 0.5 mana per second while active.
- Does not take armor value into account when absorbing damage.

## Stat Table

| Rank                    | F     | E       | D       | C       | B       | A       | S       | SS    | SSS     | X       |
| ----------------------- | ----- | ------- | ------- | ------- | ------- | ------- | ------- | ----- | ------- | ------- |
| Damage to Mana Ratio\*  | 1 : 2 | 1 : 1.9 | 1 : 1.8 | 1 : 1.7 | 1 : 1.5 | 1 : 1.3 | 1 : 1.1 | 1 : 1 | 1 : 0.8 | 1 : 0.6 |
| Mana Efficiency         | 0.500 | 0.526   | 0.555   | 0.588   | 0.666   | 0.769   | 0.909   | 1.000 | 1.250   | 1.667   |
| Additional Mana         | 0     | 2       | 2       | 2       | 2       | 2       | 2       | 3     | 5       | 10      |
| Additional Mana (Total) | 0     | 2       | 4       | 6       | 8       | 10      | 12      | 15    | 20      | 30      |

> \* Example: Rank F, Every 1 damage taken consumes 2 of the player's mana.

## Empower

You can further enhance this skill by using additional tails.

### Lv 1 - Repel Force

Using an additional tail, the mana enveloping your body repels any sudden contact instead of absorbing it.

- Requires 1 tail (3 total with skill active).
- On contact, certain melee attackers are repelled away from your character.
- Each repel attempt consumes 5 mana.
- Certain ranged attacks are deflected away from you.

### Lv2 - Flame Shield

Your tails further manipulate the mana envoloping your body and insulate it. Heat is no longer absorbed as your body maintains your current temperature.

- Requires 2 tails (4 total with skill active).
- Doubles the mana consumption of Mana Shield. Disables when reaching 0 mana.
- Adds persistent fire resistance.

---

# [S] Meditation

## Description

Mana is incredibly precious to someone who practices magic. Generated by receiving the moonlight of Eweca, mana is not replenished during the day when Eweca is not in sight. But you can use this Meditation skill to put your mind into a state of extreme tranquility, increasing the mana absorption rate.

## Details

- This skill requires 1 tail to activate.
- You are inflicted with Slowness II debuff while this skill is active.
- If you take damage, your meditation skill is interrupted. The duration of the interruption is determined by your rank.

## Stat Table

| Rank                            | F    | E    | D    | C    | B     | A     | S     | SS    | SSS   | X     |
| ------------------------------- | ---- | ---- | ---- | ---- | ----- | ----- | ----- | ----- | ----- | ----- |
| Mana Recovery Rate              | 450% | 590% | 730% | 870% | 1010% | 1150% | 1290% | 1500% | 1660% | 1810% |
| Interruption Duration (seconds) | 20   | 20   | 20   | 18   | 18    | 18    | 16    | 16    | 16    | 15    |
| Additional Mana                 | 0    | 3    | 3    | 3    | 3     | 3     | 3     | 3     | 4     | 5     |
| Additional Mana (Total)         | 0    | 3    | 6    | 9    | 12    | 15    | 18    | 21    | 25    | 30    |

## Empower

You can further enhance this skill by using additional tails.

### Lv1 - Inner Focus

Your tail offloads some of the burden your meditation imposes on you.

- Requires 1 tail (2 total with skill active).
- Slowness is reduced to I.

### Lv2 - Pure Focus

The tails guide you, your burdens melt away.

- Requires 3 tails (4 total with skill active).
- Slowness is no longer applied while meditating.

### Lv3 - Mana Reap

Your tails forcibly absorb the mana around you. You feel enlightened, despite your surroundings withering away.

- Requires 5 additional tails. (6 total with skill active)
- Mana recovery rate is further enhanced. (Doubled)
- `Warning:` May remove nearby grass and plants near your character.

---

# [S] Swift Dash

## Decription

Focus mana into your legs to propel you in a direction.

## Details

- Requires 2 tails in order to activate.
- Movement speed multiplier stacks with Speed potion effects.

## Stat Table

| Rank                    | F   | E   | D   | C   | B   | A   | S   | SS  | SSS | X   |
| ----------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Movement Speed Increase | 1.1 | 1.2 | 1.3 | 1.4 | 1.5 | 1.6 | 1.7 | 1.8 | 1.9 | 2.0 |

## Empower

You can further enhance this skill by using additional tails.

### Lv1 - Swift Jump

- Requires 1 additional tail. (3 total with skill active).
- Adds a persistent Jump II buff.

### Lv2 - Swift Strike

- Requires 3 additional tails. (5 total with skill active).
- Adds a persistent strength II buff.

### Lv3 - Swift Mine

- Requires 5 additional tails. (7 total with skill active).
- Adds a persistent Haste II buff.

---

# [S] Yakan Evocation

## Description

A placeable kitsune spirit brought forth using mana. The spirit remains stationary and periodically damages a nearby enemy.

## Details

- Requires 2 tails in order to use.
- Tails revert back to idle once the Yakan despawns.
- Damage is calculated as: (Damage Multiplier \* (Intelligence / 50)) rounded up.
- Prioritizes the closest enemy to the turret first.
- Range determines how distant an enemy can be from the Yakan before a strike can occur.
- Link length determines how far away your character can be from the turret before it forcibly de-spawns.
- This skill does not target other players in PvP mode.

## Stat Table

| Rank                      | F   | E   | D   | C   | B    | A    | S   | SS  | SSS | X   |
| ------------------------- | --- | --- | --- | --- | ---- | ---- | --- | --- | --- | --- |
| Attacks Per Second        | 0.1 | 0.1 | 0.2 | 0.2 | 0.2  | 0.3  | 0.3 | 0.3 | 0.3 | 0.4 |
| Damage Multiplier         | 1   | 1   | 1   | 1   | 1.25 | 1.25 | 1.5 | 1.5 | 1.5 | 1.5 |
| Link Length (Blocks)      | 3   | 4   | 4   | 4   | 4    | 5    | 6   | 7   | 8   | 10  |
| Initial Mana Cost         | 15  | 20  | 25  | 30  | 40   | 50   | 50  | 50  | 50  | 50  |
| Mana cost per attack      | 2   | 2   | 2   | 3   | 3    | 3    | 4   | 4   | 4   | 5   |
| Range (Blocks)            | 4   | 4   | 4   | 6   | 6    | 6    | 8   | 8   | 8   | 10  |
| Spawn Duration (Seconds)  | 10  | 10  | 10  | 10  | 10   | 10   | 10  | 12  | 15  | 15  |
| Stun Duration (Seconds)\* | 0   | 0   | 0   | 0   | 0    | 0    | 0.5 | 0.5 | 0.5 | 1   |

> \* Stun duration requires Empowerment Lv3.

## Empower

You can further enhance this skill by using additional tails.

### Lv1 - Yakan Sniper

- Requires 1 additional tail. (3 total with the skill active).
- The attack range of the turret is increased by 50%.

### Lv2 - Yakan Link

- Requires 2 additional tail. (4 total with the skill active).
- Spawn duration is increased by 10 seconds.
- Link length is doubled.

### Lv3 - Yakan Shock

- Requires 3 additional tail. (5 total with the skill active).
- Adds a stun to certain enemies each time they're struck.
- Mana cost for each attack is doubled.

---
