The Makefile for a plugin is splitted into multiple parts.
* `$(WUPS_DIR)/plugin_makefile.mk` - provides some general linking flags
* `$(PLUGIN_DIR)/Makefile` - A generic Makefile that should fit for all plugin
* `$(PLUGIN_DIR)/makefile.mk` - The part that is plugin specific

The `plugin_makefile.mk` will be installed automatically into the _WUPS_DIR_ inside the _DEVKITPRO_ when installing the [WUPS library](https://github.com/Maschell/WiiUPluginSystem/wiki/Installing-the-required-libraries#wups-library).  

The `Makefile` and `makefile.mk` can be found inside the [example plugin](https://github.com/Maschell/WiiUPluginSystem/tree/master/plugins/example_plugin). When using the [Code::Blocks template](https://github.com/Maschell/WiiUPluginSystem/wiki/Using-project-templates-in-Code::Blocks), these will be provided.

# makefile.mk
The `makefile.mk` should be self explanatory, but common changes will be explained here.

## Defined variables that can be used
Inside the `makefile.mk` multiple variables are already set, here is a short overview.

| Varibale | Value |
| --- | --- |
| $(DEVKITPRO) | Refers to the devkitPro directory |
| $(DEVKITPPC) | Refers to the devkitPPC directory |
| $(WUPSDIR) | Refers to the directory of the installed WUPS libary |
| $(PORTLIBS) | Refers to the directory of the installed portlibs |
| $(GCC_VER) | Contains the installed/used GCC version |

## Enable logging
```Makefile
# Compiling the projects with libutils logging code?
DO_LOGGING := 1
```
This is a [libutils](https://github.com/Maschell/libutils) specific option. When it's set to 0, no logging related code will be compiled into the binary.

## Input / Output
```Makefile
# Target filename
TARGET              := $(notdir $(CURDIR)).mod

# Source directories
SOURCES             := src

# Data directories
DATA                :=	

# Include directories
INCLUDES            := src
```

* `TARGET` defines the output filename. `$(notdir $(CURDIR)).mod` is the default value which result in DIR_NAME.mod. The file extenstion needs to be `.mod` to be recognized by the plugin loader.  
* `SOURCES` defines a _list_ of directories that will be scanned for C,C++ and .s files. Multiple folder are seperated by a space.  
* `DATA` defines a _list_ of directories that will be scanned for binary files (Like fonts, sounds, images). Multiple folder are seperated by a space.  
* `INCLUDES` defines a _list_ of directories that will be scanned for head files (.h and .hpp). Multiple folder are seperated by a space. 

## Compiler and linking flags
```Makefile
#---------------------------------------------------------------------------------
# options for code generation
#---------------------------------------------------------------------------------
# Extra C compiler flags
CFLAGS              := 
# Extra C++ compiler flags
CXXFLAGS            := 
# Extra linking flags for all linking steps
LD_FLAGS            := 
# extra linking flags for linking the temporarily elf file (using ld)
LD_FLAGS_ELF        := 
# extra linking flags for linking the final mod file (using gcc/g++)
LD_FLAGS_MOD := 
```
Set `CFLAG` to specify extra `C compiler` flags. Set `CXXFLAG` to specify extra `C++ compiler` flags.
For linking, flags can be set for three different places. `LD_FLAGS_ELF` sets extra flags for the temporarily linking step. `LD_FLAGS_MOD` sets flags for the final step, which will link the previously created .elf with static libaries. 
`LD_FLAGS` sets linking flags for borth steps at once.

## Linking with libraries
```Makefile

#---------------------------------------------------------------------------------
# list of directories containing libraries, this must be the top level containing
# include and lib
#---------------------------------------------------------------------------------
LIBDIRS             := $(WUPSDIR) $(PORTLIBS)

#---------------------------------------------------------------------------------
# any extra libraries we wish to link with the project
#---------------------------------------------------------------------------------
LIBS                := -lwups -lutils -ldynamiclibs
#---------------------------------------------------------------------------------
# Will be added to the final lib paths
# example: 
# -L$C:/library1/lib
#---------------------------------------------------------------------------------
EXTERNAL_LIBPATHS   := 
                        
#---------------------------------------------------------------------------------
# Will be added to the final include paths
# -IC:/library1/include
#---------------------------------------------------------------------------------
EXTERNAL_INCLUDE    :=  -I$(PORTLIBS)/include/libutils
```
Libraries that will be linked in, need to defined in `LIBS`, seperated by a space.  
The path which contains the according binaries is defined in `EXTERNAL_LIBPATHS` (with `-L` as prefix), the path to the header in `EXTERNAL_INCLUDE` (with `-I` as prefix), seperated by a space. `EXTERNAL_INCLUDE` is also used to define other external include files.  
`LIBDIRS` can be used as a shortcut. It refers to directory containing the binaries of the libary in a subfolder called `lib`, and the header in a subfolder called `include`.  

```
LIBDIRS             := $(WUPSDIR)
```
is equivalent to 
```
EXTERNAL_LIBPATHS   :=  -L$(WUPSDIR)/lib
EXTERNAL_INCLUDE    :=  -I$(WUPSDIR)/include
```