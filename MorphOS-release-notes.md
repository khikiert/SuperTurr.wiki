# Super Turr Alpha 19.05.25 release notes - MorphOS

### GAME CONTENTS

the [MorphOS SuperTurr Alpha 19.05.25](https://github.com/khikiert/SuperTurr/releases/tag/MorphOSAlpha19.05.25) distribution contains:
1. SuperTurr-Alpha190525-MorphOS.lha archive

   - game source code (/src directory)
   - gfx/sfx/music/game data (/data directory)
   - MorphOS game binary (super_turr)
   - the original Super Tux 0.1.3 readme files
   - other files and directories contained in original Super Tux 0.1.3
     distribution and required for running the game or compiling the sources
     (note: configure.ac and Makefile.am contents have been modified a bit to
     get rid of warnings throwed by autogen.sh)

2. readme file (SuperTurr-Alpha190525-MorphOS_README.txt)


-------------------------------------------------------------------------------

### LEVELS EDITOR

**NOTE:** the editor in MorphOS version theoretically works, but the editable
         level subset list displays nothing...

you can edit the game levels by using the built-in editor. It isn't very 
comfortable at this point, though, as the number of tiles you can choose from 
is limited to about 20 which is quite insufficient when the Super Turr levels
are built of hundreds of them...<br>

the map tiles are specified in:
   - **/data/images/worldmap/antarctica.stwt**

sprite animation frames are specified in:
   - **/data/supertux.strf**

level tilesets are specified in:
   - **/data/images/tilesets/supertux.stgt**
   - **/data/images/tilesets/main.stgt**
   - **/data/images/tilesets/[others].stgt**

edit appropriate ones of the above to change the set used in levels editor.


-------------------------------------------------------------------------------

### SYSTEM REQUIREMENTS

powerSDL libraries are required to run Super Turr on MorphOS. Download
them from [aminet](http://aminet.net), then run Install.
launch the game by running super_turr

the included binary was succesfully tested with powerSDL 16.1 libraries
installed on Mac Mini running MorphOS 3.10


-------------------------------------------------------------------------------

### KNOWN BUGS

   - after losing life #0 the game continues with lives counter
                  showing -1...
   - title gfx animation doesn't work
   - pressing right Ctrl in keyboard settings actually sets the bind to left
        Ctrl... You can change the key bindings manually by editing
        .supertux/config file contents, but it won't work anyway
   - no menu background transparency (although it's probably the powerSDL libs
        issue)


-------------------------------------------------------------------------------

### COPYING AND LICENSE

Super Turr Alpha 19.05.25 MorphOS release is distributed under the GNU GPL license. For details, see the COPYING
file included in the game archive.


-------------------------------------------------------------------------------