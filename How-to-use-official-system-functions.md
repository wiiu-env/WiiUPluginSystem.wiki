# Overview
On the Wii U all system libraries are linked dynamically  (with a few exceptions), not statically. This means the libraries are provides as extra files (.rpl) and loaded when needed.

There are two ways to load an use `.rpl` files.
1. The loader resolves any usages of libraries, resulting in a transparent dynamic linking.
2. Using system functions to explicitly load and use libraries via `OSDynLoad_Acquire `OSDynLoad_FindExport`.

# Let the loader resolve library usages.
//TODO

# Using OSDynLoad_Acquire and OSDynLoad_FindExport
**For most cases it's enough to let the loader resolve any library usages**, but you may want to load any extra (optional?) library during runtime.  

The following example code shows how load a system library ("gx2.rpl", the library used for graphics).

```C++
OSDynLoad_Module gx2ModuleHandle;
OSDynLoad_Error error = OSDynLoad_Acquire("gx2.rpl", &gx2ModuleHandle);
if(error != OS_DYNLOAD_OK){
   // Error while loading
}
```
The `OSDynLoad_Acquire` will try to find a `gx2.rpl`, the system library path and the code foldering of the currently running application are checked.
On success, the library will be loaded into memory and the pointer module handler (`gx2ModuleHandle`) filled.  
This handle can be used to get functions pointers (from the `.export` section) of library.

```
void (* GX2Init)();
OSDynLoad_FindExport(coreinit_handle, 0, "GX2Init", &GX2Init);
```
Now the function `GX2Init` could be used. 
This was a really oversimplified example, you might take a look at the [dynamic_libs](https://github.com/Maschell/dynamic_libs/).  
For more information checkout the [dynload function](https://github.com/decaf-emu/wut/blob/master/include/coreinit/dynload.h)
