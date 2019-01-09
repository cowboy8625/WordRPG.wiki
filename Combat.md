# Overview
Combat in WordRPG is turn-based and takes place in an isolated encounter between the player and one-three enemies of various races, classes, and levels.

# Enemy Ranks
Enemies can be divided into three broad ranks and present an challenge to the player at equivalent strength & level:
* Grunt/Minion
* Lieutenant
* Boss

Balance of enemy ranks is based on:
Player = 3 Grunts = 2 LTs = 1 Boss @~50% success

By relying on exploiting weaknesses, temporary buffs, and strategy the player should be able to achieve 95% success rate against equivalent strength of enemies.

# Base To-Hit Formula
[to_hit_chance * modifiers * Random]

Note:There is always a 5% chance that an attack will miss and a 5% chance that the attack will be a 'critical'.

# Damage Formula
[base_damage * modifiers]

# Modifiers ##
We'll want to enumerate what these things are and how they modify the base formulas
Modifiers to to-hit chance:
* Player Stats
* Player Class
* Equipped items/weapons
* Enemy level (relative to player)
* Enemy stats
* Status (temporary buffs, wounded, stunned, etc.)

Modifiers to to-damage:
* Player stats
* Player Class
* Equipped items/weapons
* Enemy level (relative to player)
* Enemy stats
* Status (temporary buffs, wounded, stunned, etc.)