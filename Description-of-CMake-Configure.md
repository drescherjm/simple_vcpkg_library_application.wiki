```
cmake -S .. -B . -DCMAKE_TOOLCHAIN_FILE="..\vcpkg\scripts\buildsystems\vcpkg.cmake" -G "Visual Studio 17 2022"
```
#### Description of this command:
1. `-S ..`
<br>This means that the source code is up 1 folder in the `C:\Users\User\Projects\simple_vcpkg_library_application` folder.
2. `-B .`  
This means to put the build output in the current folder.
3. `-DCMAKE_TOOLCHAIN_FILE="..\vcpkg\scripts\buildsystems\vcpkg.cmake"`  
Injects and integrates [vcpkg](https://github.com/Microsoft/vcpkg) scripts into CMake. Before your project's code configures vcpkg will look for [[the main vcpkg.json]] and `vcpkg-configuration.json` among other files in the source folder. It will process the settings in these files and attempt to install any dependencies needed. 
4. `-G "Visual Studio 17 2022"` 
Means to build with the Microsoft compiler that is part of Visual Studio 2022.