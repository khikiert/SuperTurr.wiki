# Super Turr game rules

## version: Alpha 19.05.25
General game rules are much like in any [Super Mario Bros.](https://en.wikipedia.org/wiki/Super_Mario_Bros.) clone.
* you begin the game in ball mode. The ball
  steering is similar to the one in [Turrican II](https://en.wikipedia.org/wiki/Turrican_II:_The_Final_Fight), except that:
  1. it doesn't bounce after falling to the ground (I've decided not to
     implement that feature, as the game would be too difficult then)
  2. it's NOT invulnerable to enemies
  3. it can jump just like in normal mode and change movement direction when 
     above the ground
* bump the blocks to get diamonds and other bonuses
* collect bonuses to get from Ball to Normal mode, gain a 1UP, activate shooting ability
  or temporary shield
* since the hero's armor is malfunctioning, fired shots behaviour is also 
  different than in original Turricans
* for the same reason - there is only one weapon type available and a limit of 2 shots on a screen at once
* when hit by an enemy, the player is downgraded by one level to the previous 
  mode or loses a life
* collecting 100 diamonds gives you 1UP
* most of the enemies can be destroyed by shooting them off
* you can also jump on some enemies (i.e. walkers). They react differently
  depending on the actual type of enemy, though: a T1 walker is destroyed
  right after jumping on it, while T3 walker explodes after a short delay and
  it's highly adviced not to stand in the range of that explosion (the T2 one
  acts somewhat similar to the original, except that it doesn't explode when
  hitting a wall, but it does after jumping on it 5 times)
* swimming slows down player and enemies movement (except the swim-walkers)
* default key bindings are set as follows:
   - move right : right arrow
   - move left : left arrow
   - jump : up arrow
   - duck : down arrow
   - fire/run : space (right CTRL on Windows)
* when running, the player can jump higher. Note that when you're in ball mode
  holding or releasing the "run" key has no effect on your speed
* you have a specified amount of time to finish a level. When the time is up, you lose a life
* search for hidden wall secrets :)