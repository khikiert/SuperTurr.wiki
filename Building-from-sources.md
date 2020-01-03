# Building Super Turr

## version: Alpha 19.12.31
Get the [SuperTurr-Alpha191231.tar.gz](https://github.com/khikiert/SuperTurr/releases/tag/Alpha19.12.31) archive.<br>

Generally the build instructions are similar to the ones on previous versions. Having all of the required libraries present (see the [release readme file](https://github.com/khikiert/SuperTurr/releases/download/Alpha19.12.31/SuperTurr-Alpha191231_README.txt) for details) you just need to:

      ./autogen.sh
      ./configure
      make
      cp src/[binary] .


## version: Alpha 19.05.25
### Building on Windows
Get the [SuperTurr-Alpha190525-Windows.zip](https://github.com/khikiert/SuperTurr/releases/tag/WindowsAlpha19.05.25) archive.<br>

The sources compile succesfully using gcc 7.2.0 on [MinGW](https://sourceforge.net/projects/mingw/) (other gcc versions have not been checked).<br>
Compiling the game may require some other additional libraries. Detailed
instructions on building your own Super Tux 0.1.3 compilation are not available
on the Internet anymore, though they can be [found at web.archive.org](https://web.archive.org/web/20071108160400/http://supertux.lethargik.org/wiki/Building_on_Windows) (you may also check the INSTALL file contained in game directory).<br>
With all of the required libraries present, running the following commands
under MinGW should create the Windows game binary in /src directory:

      ./autogen.sh
      ./configure
      make

Then just place it in the main game directory.


-------------------------------------------------------------------------------

### Building on MorphOS

Get the [SuperTurr-Alpha190525-MorphOS.lha](https://github.com/khikiert/SuperTurr/releases/tag/MorphOSAlpha19.05.25) archive.<br>

Requirements for building on MorphOS:
   - [MorphOS SDK](https://morphos-team.net/downloads)
   - [powerSDL SDK](http://aminet.net/package/dev/misc/powersdl_sdk)

The sources compile succesfully using gcc 2.95.3. Any other version (4/5/6)
of the compiler throws errors. Type the following command to switch to gcc 2.95.3:

      gccselect 2.95.3
Then run:

      autogen.sh
      configure
      make

Pass your **include** and **lib** directory locations to the configure command with
**CPPFLAGS=-I...** and **LDFLAGS=-L...** if needed.<br>
After the binary has been created,
put it in the main game directory.


-------------------------------------------------------------------------------