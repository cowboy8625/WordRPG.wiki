# Overview
Combat in WordRPG is turn-based and takes place in an isolated encounter between the player and one-three enemies of various races, classes, and levels.

# Pacing
Average combat encounter should take 5-8 rounds

# Enemy Ranks
Enemies can be divided into three broad categories of difficulty:
* Grunt/Minion
* Lieutenant
* Boss

Balance of types of enemeis needed to present a fair challenge to the player is:
Player = 3 Grunts = 2 LTs = 1 Boss @~50% success

By relying on exploiting weaknesses, temporary buffs, and strategy the player should be able to achieve ~95% success rate against equivalent strength of enemies.

Enemy balance can be adjusted through:
* Hit Points
* Damage resistance/immunity
* Attack strength
* Utility spells/abilities (particularly status effects)
* Modes that require special tactics to counter (Enraged, Guarded, etc.)

# Base To-Hit Formula
[to_hit_chance * modifiers * Random]

Note:There is always a 5% chance that an attack will miss and a 5% chance that the attack will be a 'critical'.

# Damage Formula
[base_damage * modifiers]

# Modifiers ##
We'll want to enumerate what these things are and how they modify the base formula in positive or negative ways
Modifiers to to-hit chance:
* Player Stats
* Player Class
* Player items/weapons
* Enemy level (relative to player)
* Enemy stats
* Enemy abilities/equipment
* Status (temporary buffs, wounded, stunned, etc.)

Modifiers to damage:
* Player stats
* Player Class
* Player items/weapons
* Enemy level (relative to player)
* Enemy stats
* Enemy abilities/equipment
* Status (temporary buffs, wounded, stunned, etc.)