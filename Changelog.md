# Super Turr Changelog

## version: Alpha 19.12.31
### Build state
   - added game intro
   - added screen fade effect 
   - added gameover track
   - added several Turrican-sounds
   - added version number info (displayed on title screen)
   - added "walker bumped from underneath" sprites
   - adjusted sounds volume level
   - fixed Super Tux 0.1.3 bug: after selecting CREDITS and returning back to
  title screen the music played back even if it was turned off in options menu
   - fixed Super Tux 0.1.3 bug: menu background transparency didn't work on
  several OS-es (replaced SDL_MapRGB() function with SDL_MapRGBA() in
  screen.cpp)
   - fixed Super Tux 0.1.3 bug: menu background rectangle in Key Settings was too
  wide
   - fixed Super Tux 0.1.3 bug in texture.cpp: SurfaceOpenGL::draw_stretched(float
  x, float y, int sw, int sh, Uint8 alpha, bool update) method
   - fixed Super Tux 0.1.3 bug in texture.cpp: Surface::CaptureScreen() (it didn't
  check the endianess)
   - fixed: after losing last life the game continued with lives counter showing
  -1
   - the title fade-in animation now makes use of SDL_gfx libraries (in previous
  releases it was just a set of bitmaps displayed and didn't work on
  MorphOS/AmigaOS)
   - many others :)

## version: Alpha 19.05.25
### Build state
   - several levels has been initially edited (replaced background, music, enemies
  and most tiles):<br>
	Welcome to Walkers Island<br>
	The Journey Begins<br>
	Via Nostalgica<br>
	The Cave<br>
	Living in a Fridge<br>
	Dragon's Castle (part of the level still awaits editing)
   - replaced the worldmap tileset
   - changed player/enemies sprite frames and edited game data files to suit the
  game needs
   - some new enemies have been added (swimming walker and flying walker - the
  T2-style one)
   - added a few sprite animation frames (to make walkers movement look more
  naturally)
   - most of SFX have been changed and also added a few new music modules
   - replaced game title screen, also applied something that could be considered
  as a title gfx fade-in effect (which is actually a sequence of PNGs
  displayed)
   - some of the game fonts have been changed
   - parts of the source code have been edited to suit the game needs (player and
  enemies behaviour, added some sfx, looping in-game music etc.)
   - note that the game is in early **ALPHA** version! Do not be surprised
  if the sources appear to be messed up. This release is intended to give just
  a preview of what the gameplay looks like in its current state (and also to
  show that the project is not dead yet ;))

### Releases
   - [Alpha-19.12.31 Windows game binary and sources](https://github.com/khikiert/SuperTurr/releases/tag/WindowsAlpha19.12.31)
   - [Alpha-19.05.25 game binary and sources for Windows](https://github.com/khikiert/SuperTurr/releases/tag/WindowsAlpha19.05.25)
   - [Alpha-19.05.25 game binary and sources for MorphOS](https://github.com/khikiert/SuperTurr/releases/tag/MorphOSAlpha19.05.25)

-------------------------------------------------------------------------------