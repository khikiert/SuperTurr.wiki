# Building Super Turr

## version: Alpha 19.05.25
### Building on Windows
get the [SuperTurr-Alpha190525-Windows.zip](https://github.com/khikiert/SuperTurr/releases/tag/WindowsAlpha19.05.25) archive.<br>
the sources compile succesfully using gcc 7.2.0 on [MinGW](https://sourceforge.net/projects/mingw/).<br>
compiling the game may require some other additional libraries. Detailed
instructions on building your own Super Tux 0.1.3 compilation are not available
on the Internet anymore, though they can be [found at web.archive.org](https://web.archive.org/web/20071108160400/http://supertux.lethargik.org/wiki/Building_on_Windows) (you can also check the INSTALL file contained in game directory).<br>
with all of the required libraries present, running the following commands
under MinGW should create the Windows game binary in /src directory:

      ./autogen.sh
      ./configure
      make

then just place it in the main game directory.


-------------------------------------------------------------------------------

### Building on MorphOS

get the [SuperTurr-Alpha190525-MorphOS.lha](https://github.com/khikiert/SuperTurr/releases/tag/MorphOSAlpha19.05.25) archive.<br>
requirements for building on MorphOS:
   - [MorphOS SDK](https://morphos-team.net/downloads)
   - [powerSDL SDK](http://aminet.net/package/dev/misc/powersdl_sdk)

the sources compile succesfully using gcc 2.95.3. Any other version (4/5/6)
of the compiler throws errors. Run:

      gccselect 2.95.3
to switch to gcc 2.95.3.<br>
Then type the following commands:

      autogen.sh
      configure
      make

pass your **include** and **lib** directory locations to the configure command with
**CPPFLAGS=-I...** and **LDFLAGS=-L...** if needed. After the binary has been created,
put it in the main game directory.


-------------------------------------------------------------------------------