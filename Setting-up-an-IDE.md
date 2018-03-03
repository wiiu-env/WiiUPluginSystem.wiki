# Code::Blocks
This page is about setting up CodeBlocks for developing Wii U Homebrew using the DevkitPPC toolchain.  
If you haven't already set up the toolchain, [follow this tutorial](https://github.com/Maschell/WiiUPluginSystem/wiki/Setting-up-the-Toolchain).  
You also should've installed the required libraries by now. If not check out: [Installing the required libraries](https://github.com/Maschell/WiiUPluginSystem/wiki/Installing-the-required-libraries)  

Code::Blocks is free and can be downloaded here: http://www.codeblocks.org/
Download and install it.

## Setting up the compiler
The Wii U is using custom Makefiles, but Code::Blocks still needs to have an valid compiler/toolchain set. Using this tutorial we are overriding an existing compiler setting. If you are using it for non-WiiU projects, make sure to make an backup / copy.  
Once you have opened Code::Blocks, you can access the compiler options via `Settings->Compiler...` on the menu bar.
1. Select the `GNU GCC Compiler for PowerPC (HighTec)` in the dropdown menu.
2. Press `Set as default`
3. Click on the `Toolchain executables` tab.
4. Set `Compiler's installation directory` to the bin folder of your DEVKITPPC installation (on windows probably `C:\devkitPro\devkitPPC\bin`)
5. Set `C compiler` to `powerpc-eabi-gcc` (on windows `powerpc-eabi-gcc.exe`)
6. Set `C++ compiler` to `powerpc-eabi-g++` (on windows `powerpc-eabi-g++.exe`)
7. Set `C++ compiler` to `powerpc-eabi-g++` (on windows `powerpc-eabi-g++.exe`)
8. Set `Linker for dynamic libs:` to `powerpc-eabi-g++` (on windows `powerpc-eabi-g++.exe`)
9. Set `Linker for static libs:` to `powerpc-eabi-ar` (on windows `powerpc-eabi-ar.exe`)
10. Set `Make program` to `make` (on windows `make.exe`)
11. Save the settings by clicking on `Ok`

An example configuration can be found here:  
![Example configuration of the compiler in Code::Blocks](https://i.imgur.com/cnfkmHR.gif)

## Creating a new project for a plugin.

### Setting up a plugin template.
The Wii U Plugin also provides an example Code::Blocks project which can be used as a template.  
It can be found in the following directoy of this repository:  
`ide_templates\codeblocks`  
The directory contains a project file (`windows_template.cbp`), a example source file (`src/main.cpp`) and a default Makefile (`Makefile`).
Once you've opened the project in Code::Blocks, make sure you can compile it. Press `Ctrl + F11` to call `make clean && make`. You can also do `right click -> Rebuild` on the project.  

If everything was setup correctly, you should see this in the console:
``` Bash
Running command: make -j8
main.cpp
linking ... output.elf
checking for missing symbols ...
linking ... /g/Programmieren/WiiUPluginSystem/ide_templates/codeblocks/codeblocks.mod
```

Now you are ready to save it as an user template. To do this, click on `File -> Save project as template` and enter an template name.  

![Adding project as template](https://i.imgur.com/nUYEsEC.gif)

### Creating a plugin using the template
1. Clicking on `File -> New -> From template` on the menu bar.
2. Choose the template you have just created
3. Press `Go`
4. Choose a destination folder
5. Choose a name for the project
6. Profit  

![Created a project from a user template](https://i.imgur.com/KKAbz4n.gif)