This page is a work in progress. If you have any questions about using this, please contact @Miguelito on the modding discord for help.

<br>

This module provides a lot of utility for Survivor/Skill creation, still lacking a lot of features.

# Survivor Creation Process 

## Setting up a basic Survivor

### Sprites

These can be imported from the mod's local files or taken directly from the game. You can use the `Resource` module for this. <br>
You will need 3 static sprites :
* A portrait sprite : `68x68` pixels
* A small portrait sprite : `27x27` pixels
* A sprite for each skill (or a sprite sheet) : `24x24` pixels

You will also need **at least** 4 sprite animations (sprite sheets):
* `Idle` animation
* `Walk` animation
* `Jump` animation
* `Death` animation

To set all of these values, use the function `Survivor.setup_survivor()`.
