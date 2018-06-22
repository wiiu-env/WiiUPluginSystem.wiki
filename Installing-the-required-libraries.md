**To compile/install any of this, you need DEVKITPRO and DEVKITPPC installed and set in your environment.**  
**If you haven't done this yet, you can [follow this tutorial](https://github.com/Maschell/WiiUPluginSystem/wiki/Setting-up-the-Toolchain).**

# Common Wii U libraries
The plugins can be linked with any static library. For the Wii U there are already some helpful libraries available.
## Required libraries

You can follow the following tutorial or just the automatic installation bash script (requires 7z and git):  
https://github.com/Maschell/WiiUPluginSystem/blob/master/installupdateportlibs.sh  
The script is automatically cloning, updating the repositories and build and install the libraries afterwards. Just re-run it to update the libraries

### dynamic_libs
To able to compile plugins, you need to install the _dynamic_libs_.  
Clone the **lib** branch of the dynamic_libs repository with the following command:
```Bash
git clone https://github.com/Maschell/dynamic_libs.git -b lib
```
Inside the just cloned repository are other dependencies that are needed by the _dynamic_libs_. Copy the content of the `libs/portlibs.zip` archive into your DEVKITPRO directory.  
Then you should be able to compile and install the librariy with.
```Makefile
make
make install
```
## Recommended
The following libraries are recommended to be installed.

### libutils
The _libutils_ is a collection of common utilities like logging or memory management.  
Simply clone the repository and compile/install it.
```Bash
git clone https://github.com/Maschell/libutils.git
cd libutils
make
make install
```

Individual plugins may require more libraries

### Libraries required for the compiling the loader
To be able to compile the loader, you need these libraries:  

- [libiosuhax](https://github.com/dimok789/libiosuhax) (Build WITHOUT the WUT flag set.)
- [libfat](https://github.com/aliaspider/libfat/) (Build with `make wiiu-release && make wiiu-install`)
- [libntfs](https://github.com/Maschell/libntfs-wiiu) (Build with make wiiu-install)
- [dynamic_libs](https://github.com/Maschell/dynamic_libs/tree/lib) for access to the functions.
- [libutils](https://github.com/Maschell/libutils) for common functions.  
- [libgui](https://github.com/Maschell/libgui) for the gui elements.

Install them according to their readmes.

# WUPS library
To be able to create own plugins, you need the Wii U Plugin System library.
You also need the _dynamic_libs_ library from the first part of this tutorial.  

## Download the lib
Clone the WiiUPluginSystem repository.

```Bash
git clone --recursive https://github.com/Maschell/WiiUPluginSystem.git
```

## Compiling and installing
Then call the following command in the root directory.
```Makefile
make
make install
```
The "make" builds the library, the "make install" copies it into your DEVKITPRO folder.
