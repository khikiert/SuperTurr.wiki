# Super Turr release notes

## version: Alpha 19.12.31
### Game contents

The [Alpha 19.12.31 distribution](https://github.com/khikiert/SuperTurr/releases/tag/Alpha19.12.31) contains:
- SuperTurr-Alpha191231.tar.gz archive
   * game source code (src\ directory)
   * gfx/sfx/music/game data (data\ directory)
   * Windows game binary (superturr.exe)
   * [SDL](https://en.wikipedia.org/wiki/Simple_DirectMedia_Layer) 1.2.14 library (SDL.dll)
   * SDL_mixer 1.2.4 library (SDL_mixer.dll)
   * SDL_image 1.2.3 distribution libraries (SDL_image.dll, jpeg.dll,
     libpng1.dll, zlib.dll)
   * SDL_gfx 2.0.25 library (libSDL_gfx-15.dll) and its sources for
     compiling additional GFX functions
   * the original [Super Tux](https://en.wikipedia.org/wiki/SuperTux) 0.1.3 readme files
   * other files and directories contained in the original Super Tux 0.1.3
     distribution and required for running the game or compiling the
     sources


-------------------------------------------------------------------------------

## version: Alpha 19.05.25
### Game contents - Windows

The [Windows SuperTurr Alpha 19.05.25 distribution](https://github.com/khikiert/SuperTurr/releases/tag/WindowsAlpha19.05.25) contains:
- SuperTurr-Alpha190525-Windows.zip archive
   * game source code (src\ directory)
   * gfx/sfx/music/game data (data\ directory)
   * Windows game binary (super_turr.exe)
   * [SDL](https://en.wikipedia.org/wiki/Simple_DirectMedia_Layer) 1.2.14 library (SDL.dll)
   * SDL_mixer 1.2.4 library (SDL_mixer.dll)
   * SDL_image 1.2.3 distribution libraries (SDL_image.dll, jpeg.dll,
     libpng1.dll, zlib.dll)
   * the original [Super Tux](https://en.wikipedia.org/wiki/SuperTux) 0.1.3 readme files
   * other files and directories contained in Super Tux 0.1.3
     distribution and required for running the game or compiling the sources
- Game readme file (SuperTurr-Alpha190525-Windows_README.txt)


-------------------------------------------------------------------------------

### Game contents - MorphOS

The [MorphOS SuperTurr Alpha 19.05.25 distribution](https://github.com/khikiert/SuperTurr/releases/tag/MorphOSAlpha19.05.25) contains:
- SuperTurr-Alpha190525-MorphOS.lha archive:
   * game source code (/src directory)
   * gfx/sfx/music/game data (/data directory)
   * MorphOS game binary (super_turr)
   * the original Super Tux 0.1.3 readme files
   * other files and directories contained in Super Tux 0.1.3
     distribution and required for running the game or compiling the sources
     (**NOTE:** configure.ac and Makefile.am contents have been modified a bit to
     get rid of warnings throwed by autogen.sh)
- Game readme file (SuperTurr-Alpha190525-MorphOS_README.txt)


-------------------------------------------------------------------------------

### System requirements - Windows

Following additional libraries are required to run the Alpha 19.12.31 compilation on Windows:
   - libgcc_s_dw2-1.dll (i386 version)
   - libstdc++-6.dll (i386 version)
   - libwinpthread-1.dll (i386 version)
Suitable versions of both can be found in [MinGW development environment](https://sourceforge.net/projects/mingw/). Put them in the directory containing
the game binary and it should launch without any errors by running
superturr.exe file.

The included binary was succesfully tested with the above libraries on
different PCs running:
   - Windows 10 (64-bit)
   - Windows 7 Home Premium SP1 (32-bit)
   - Windows 7 Professional SP1 (64-bit)
   - Windows XP SP3 (32-bit)

In general, it should run on any Windows version that supports Super Tux 0.1.3.


-------------------------------------------------------------------------------

### System requirements - MorphOS

[powerSDL libraries](http://aminet.net/package/dev/misc/powersdl_sdk) are required to run Super Turr on MorphOS.

The included binary was succesfully tested with powerSDL 16.1 libraries
installed on Mac Mini running MorphOS 3.10


----------------------------------------------------

### Levels editor

**NOTE:** the editor in MorphOS version theoretically works, but the editable
         level subset list displays nothing...

You can edit the game levels by using the built-in editor. It isn't very 
comfortable at this point, though, as the number of tiles you can choose from 
is limited to about 20 which is quite insufficient when the Super Turr levels
are built of hundreds of them...<br>

The map tiles are specified in:

      /data/images/worldmap/antarctica.stwt

Sprite animation frames are specified in:

      /data/supertux.strf

Level tilesets are specified in:

      /data/images/tilesets/supertux.stgt
      /data/images/tilesets/main.stgt
      /data/images/tilesets/[others].stgt

Edit appropriate ones of the above to change the set used in levels editor.


----------------------------------------------------

### Known bugs

   - **[ MOS ]** pressing right Ctrl in keyboard settings actually sets the bind to left
         Ctrl... You can change the key bindings manually by editing
         /.supertux/config file contents, but it won't work anyway<br>
   - **[ MOS ]** sometimes the game hangs up on quitting (which has probably something
         to do with the screen fade effect)
   - **[ MOS ]** the game may hang up after finishing the last level
   - **[ general ]** the water splash sounds tend to overlap each other, causing the
         volume to be annoyingly high
   - **FIXED [MOS / Windows ]** after losing life #0 the game continues with lives counter
                  showing -1...<br>
   - **FIXED [MOS]** displaying title gfx animation doesn't work<br>
   - **FIXED [MOS]** no menu background transparency (although it's probably the powerSDL libs
        issue)


----------------------------------------------------

### Credits

Super Turr is a fan-made remake based on [Super Tux 0.1.3 source code](https://sourceforge.net/projects/super-tux/files/supertux/0.1.3/).
	
The main game character is based on Turrican character created by [Manfred Trenz](https://en.wikipedia.org/wiki/Manfred_Trenz).

The **Alpha 19.12.31** release uses additional gfx from the following games:
   - [Gods](https://en.wikipedia.org/wiki/Gods_(video_game)) (original Amiga game graphics designed by [Bitmap Brothers](https://en.wikipedia.org/wiki/The_Bitmap_Brothers), Super Turr uses tiles taken from [Windows remake by JOTD](http://jotd.pagesperso-orange.fr/gods/))
   - [Turrican](https://en.wikipedia.org/wiki/Turrican) (Amiga version by [Factor 5](https://en.wikipedia.org/wiki/Factor_5))
   - [Turrican II: The Final Fight](https://en.wikipedia.org/wiki/Turrican_II:_The_Final_Fight) (Amiga version by Factor 5)
   - [Turrican 3: Payment Day](https://en.wikipedia.org/wiki/Mega_Turrican) (Amiga version by Factor 5)
   - [Super Turrican](https://en.wikipedia.org/wiki/Super_Turrican_(SNES)) (SNES version by Factor 5)
   - Turrican 2005 (Mobile version by [THQ](https://en.wikipedia.org/wiki/THQ))

Map tiles by [Buch](https://opengameart.org/users/buch)

Title screen background image:
   - [https://meowx.com/](https://meowx.com/)
   - [https://opengameart.org/content/magma-spacescapes](https://opengameart.org/content/magma-spacescapes)

Using additional sfx from the following games:
   - Turrican (Amiga version by Factor 5)
   - Turrican II: The Final Fight (Amiga version by Factor 5)
   - Turrican 3: Payment Day (Amiga version by Factor 5)

The Super Turr Alpha 19.12.31 distribution contains following additional music modules:
   - [Gods Title Remix](http://amp.dascene.net/downmod.php?index=6500) by [Barry Leitch](https://en.wikipedia.org/wiki/Barry_Leitch)
   - [Turrican Chip RMX](https://modarchive.org/index.php?request=view_by_moduleid&query=144894) by Malibu

The remake idea, music (except the modules mentioned above), gfx modifications,
additional sprite frames, sfx ripping, source code modifications and putting
it all together by Krystian Hikiert.


----------------------------------------------------

### Copying and License

Super Turr game is distributed under the [GNU GPL 2.0 license](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).<br>

SDL, SDL_mixer, SDL_image and SDL_GFX libraries contained in Windows game version are distributed under the terms of [GNU
LGPL license](http://www.gnu.org/copyleft/lesser.html). The libraries and its
source code can be downloaded from [http://www.libsdl.org/](http://www.libsdl.org/).


----------------------------------------------------