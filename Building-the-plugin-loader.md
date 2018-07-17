**To compile/install any of this, you need DEVKITPRO and DEVKITPPC installed and set in your environment.**  
**If you haven't done this yet, you can [follow this tutorial](https://github.com/Maschell/WiiUPluginSystem/wiki/Setting-up-the-Toolchain).**

# Installing Wii U libraries
To be able to build the plugin loader, it needs some dependencies to be installed.

- [libiosuhax](https://github.com/dimok789/libiosuhax) (Build WITHOUT the WUT flag set.)
- [libfat](https://github.com/Maschell/libfat/) (Build with `make wiiu-release && make wiiu-install`)
- [libntfs](https://github.com/Maschell/libntfs-wiiu) (Build with make wiiu-install)
- [dynamic_libs](https://github.com/Maschell/dynamic_libs/tree/lib) (lib branch) for access to the functions.
- [libutils](https://github.com/Maschell/libutils) (non wut version) for common functions.  
- [libgui](https://github.com/Maschell/libgui) (non wut version) for the gui elements.

Install them according to their readmes. Don't forget to install their dependencies.

# Installing the WUPS library
To install the WUPS library, [see this wiki page](https://github.com/Maschell/WiiUPluginSystem/wiki/Installing-the-required-libraries).

# Building

When the toolchain and the libraries (including the WUPS library) are installed, you can simply build the plugin loader with
```Makefile
make
```