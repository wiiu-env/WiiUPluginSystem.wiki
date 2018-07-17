# WUPS library
To be able to create own plugins, you need the Wii U Plugin System library.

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
