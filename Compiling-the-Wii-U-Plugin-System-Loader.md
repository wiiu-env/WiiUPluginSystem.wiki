# Requirements
To be able to compile the loader, you need to already have installed the [toolchain](https://github.com/Maschell/WiiUPluginSystem/wiki/Setting-up-the-Toolchain) and [required libs](https://github.com/Maschell/WiiUPluginSystem/wiki/Installing-the-required-libraries). Make sure to also install DevkitARM!  
Most of this wiki page will just installed more libs.

# Compiling the loader


## Installing even more libraries
The loader has some dependencies, a full list can be found here:  
- [libiosuhax](https://github.com/dimok789/libiosuhax) (Build WITHOUT the WUT flag set.)
- [libfat](https://github.com/aliaspider/libfat/)
- [libntfs](https://github.com/Maschell/libntfs-wiiu) (Build with make wiiu-install)
- [dynamic_libs](https://github.com/Maschell/dynamic_libs/tree/lib) for access to the functions.
- [libutils](https://github.com/Maschell/libutils) for common functions.  
- [libgui](https://github.com/Maschell/libgui) for the gui elements.

Install the according to their readmes. Don't forget to install their dependencies.

**Note: Don't forget to install the [WUPS library](https://github.com/Maschell/WiiUPluginSystem/wiki/Installing-the-required-libraries#wups-library)**

### Other dependencies

All needed dependencies are in the "loader/libs" folder of this repository. Extract the "portlibs.zip" archive into your devkitPro directory.
The archive includes:

- zlib

## Compiling

Then call the following command in the "loader" directory.

``` Bash
make
```

This should create an `wiiupluginloader.elf` which can be loaded with the Homebrew Launcher.

# Notes
- When you change code in the mocha files, this isn't detected by the Makefile. You need to do a `make clean` beforehand in this case.