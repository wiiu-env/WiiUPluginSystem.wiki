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

### Creating a project from the scratch
Existing source files, can be turned into a Code::Blocks project. This requires an existing Makefile was will be used.  

**Creating the project files**

1. Click on `File -> New -> Project` on the menu bar.
2. Choose `Empty project` and press `Go`
3. Click on `Next`
4. Set a project title
5. Fill in the path of the (existing) project
6. Make sure the `resulting filename` is correct (removing on directory)
7. Press on `Next`
8. Choose the `GNU GCC Compiler for PowerPC (HighTec)`
9. Press `Finish`

**Configure the project - setting custom makefile**
1. Right click on the project and choose `Properties`
2. Tick the checkbox at `This is a custom Makefile`, to a custom Makefile.
3. Save the settings by clicking on `Ok`
4. Right click on the project and choose `Build options`
5. Go to the tab `"Make" commands`
6. Set `Build project/target` to `make -j8`
7. Set `Clean project/target` to `make clean`
8. Save the setting by pressing `Ok`

**Configure the project - adding include paths**  
To have the best experience with the auto-completion, you need to add the header of all linked static libs.  
This can be done with the following steps:  
1. Right click on the project and choose `Properties`
2. Open the C/C++ parser options` tab
3. Add all missing include path using the `Add` button.
4. Save the settings by pressing `Ok`.

Common include paths would be:
```
C:\devkitPro\wups\include
C:\devkitPro\portlibs\ppc\include
C:\devkitPro\portlibs\ppc\include\libutils
```

**Adding the source files**  
To add the source files:  
1. Right click on the project and choose `Add files recursively...`
2. Choose the project folder (should be default)
3. Click on `Ok`
4. Click again on `Ok`
5. Click one last time on `Ok`  

Now you should see your source files and can modify them. Try to build the project with `CTRL + F9`  

![Creating a new project from the scratch](https://i.imgur.com/SpU4lbj.gif)

## Setting up a plugin template.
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

## Creating a plugin using the template
1. Click on `File -> New -> From template` on the menu bar.
2. Choose the template you have just created
3. Press `Go`
4. Choose a destination folder
5. Choose a name for the project
6. Profit  

![Created a project from a user template](https://i.imgur.com/KKAbz4n.gif)