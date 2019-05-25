# Super Turr Alpha 19.05.25 release notes - Windows

### GAME CONTENTS

the [Windows SuperTurr Alpha 19.05.25](https://github.com/khikiert/SuperTurr/releases/tag/WindowsAlpha19.05.25) distribution contains:

1. SuperTurr-Alpha190525-Windows.zip archive
   - game source code (src\ directory)
   - gfx/sfx/music/game data (data\ directory)
   - Windows game binary (super_turr.exe)
   - SDL 1.2.14 library (SDL.dll)
   - SDL_mixer 1.2.4 library (SDL_mixer.dll)
   - SDL_image 1.2.3 distribution libraries (SDL_image.dll, jpeg.dll,
     libpng1.dll, zlib.dll)
   - the original Super Tux 0.1.3 readme files
   - other files and directories contained in original Super Tux 0.1.3
     distribution and required for running the game or compiling the sources

2. readme file (SuperTurr-Alpha190525-Windows_README.txt)


-------------------------------------------------------------------------------

### LEVELS EDITOR

you can edit the game levels by using the built-in editor. It isn't very 
comfortable at this point, though, as the number of tiles you can choose from 
is limited to about 20 which is quite insufficient when the Super Turr levels
are built of hundreds of them...<br>

the map tiles are specified in:
   - **data\images\worldmap\antarctica.stwt**

sprite animation frames are specified in:
   - **data\supertux.strf**

level tilesets are specified in:
   - **data\images\tilesets\supertux.stgt**
   - **data\images\tilesets\main.stgt**
   - **data\images\tilesets\[others].stgt**

edit appropriate ones of the above to change the set used in levels editor.


-------------------------------------------------------------------------------

### SYSTEM REQUIREMENTS

following additional libraries are required to run this compilation:
   - libgcc_s_dw2-1.dll (i386 version)
   - libwinpthread-1.dll (i386 version)
suitable versions of both can be found in [MinGW development environment](https://sourceforge.net/projects/mingw/). Put them in the directory containing
the game binary and it should launch without any errors by running
super_turr.exe

the included binary was succesfully tested with the above libraries on
different PCs running:
   - Windows 10 (64-bit)
   - Windows 7 Home Premium SP1 (32-bit)
   - Windows 7 Professional SP1 (64-bit)
   - Windows XP SP3 (32-bit)
in general, it should run on any Windows version that supports Super Tux 0.1.3


-------------------------------------------------------------------------------

### KNOWN BUGS

   - after losing life #0 the game continues with lives counter
                  showing -1...


-------------------------------------------------------------------------------

### COPYING AND LICENSE

Super Turr Alpha 19.05.25 Windows rekease is distributed under the GNU GPL license. For details, see the COPYING
file included in the game archive.<br>
SDL, SDL_mixer and SDL_image libraries are distributed under the terms of [GNU
LGPL license](http://www.gnu.org/copyleft/lesser.html). The libraries and its
source code can be downloaded from [http://www.libsdl.org/](http://www.libsdl.org/)


-------------------------------------------------------------------------------