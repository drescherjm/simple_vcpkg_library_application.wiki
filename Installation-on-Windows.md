The first step would be to make sure you install at least 1 of these tools to work with git repositories: 
1. [git](https://git-scm.com/downloads) 
2. [GitHub Desktop](https://desktop.github.com/download)
3. [GitHub CLI](https://cli.github.com)

One way to easily install these is to use [winget]() 
<br>[[Install Git tools using Winget]]

### Select a folder for your projects:
For this example I created a Projects folder in the user profile. I opened PowerShell and typed
```
PS C:\Users\User> mkdir .\Projects


    Directory: C:\Users\User


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         9/18/2025   9:08 PM                Projects


PS C:\Users\User> cd .\Projects
PS C:\Users\User\Projects> 
```
### Then clone vcpkg:
```
PS C:\Users\User\Projects> git clone https://github.com/microsoft/vcpkg.git
Cloning into 'vcpkg'...
remote: Enumerating objects: 286204, done.
remote: Counting objects: 100% (558/558), done.
remote: Compressing objects: 100% (285/285), done.
remote: Total 286204 (delta 451), reused 273 (delta 273), pack-reused 285646 (from 4)
Receiving objects: 100% (286204/286204), 89.29 MiB | 35.23 MiB/s, done.
Resolving deltas: 100% (191089/191089), done.
Updating files: 100% (12811/12811), done.
PS C:\Users\User\Projects> dir


    Directory: C:\Users\User\Projects


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         9/18/2025   9:29 PM                vcpkg


PS C:\Users\User\Projects>
```

### Then bootstrap vcpkg:
```
PS C:\Users\User\Projects> cd .\vcpkg\
PS C:\Users\User\Projects\vcpkg> .\bootstrap-vcpkg.bat
Downloading https://github.com/microsoft/vcpkg-tool/releases/download/2025-09-03/vcpkg.exe -> C:\Users\User\Projects\vcpkg\vcpkg.exe... done.
Validating signature... done.

vcpkg package management program version 2025-09-03-4580816534ed8fd9634ac83d46471440edd82dfe

See LICENSE.txt for license information.
Telemetry
---------
vcpkg collects usage data in order to help us improve your experience.
The data collected by Microsoft is anonymous.
You can opt-out of telemetry by re-running the bootstrap-vcpkg script with -disableMetrics,
passing --disable-metrics to vcpkg on the command line,
or by setting the VCPKG_DISABLE_METRICS environment variable.

Read more about vcpkg telemetry at docs/about/privacy.md
PS C:\Users\User\Projects\vcpkg>
```

### Go back to the Projects folder:
```
PS C:\Users\User\Projects\vcpkg> cd ..
PS C:\Users\User\Projects>
```

### Then clone this repository.
```
PS C:\Users\User\Projects> git clone https://github.com/drescherjm/simple_vcpkg_library_application.git
Cloning into 'simple_vcpkg_library_application'...
remote: Enumerating objects: 38, done.
remote: Counting objects: 100% (38/38), done.
remote: Compressing objects: 100% (25/25), done.
remote: Total 38 (delta 9), reused 31 (delta 5), pack-reused 0 (from 0)
Receiving objects: 100% (38/38), 6.64 KiB | 3.32 MiB/s, done.
Resolving deltas: 100% (9/9), done.
PS C:\Users\User\Projects> dir


    Directory: C:\Users\User\Projects


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         9/18/2025   9:43 PM                simple_vcpkg_library_application
d-----         9/18/2025   9:41 PM                vcpkg
```

### Install CMake and Visual Studio:
[[Install CMake and Visual Studio 2022 Community With Winget]]

### Restart PowerShell and get in the Projects folder:
If you needed to install anything in the last step its a good idea to restart PowerShell. I am using PowerShell in a tab in [Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal)

```
PS C:\Users\User> cd Projects
PS C:\Users\User\Projects> 
```

### Create the build folder for the project:
With CMake it's [preferred to do out of source building](https://cmake.org/cmake/help/book/mastering-cmake/chapter/Getting%20Started.html#directory-structure). 

So here we will change directory to the folder containing the code for this repository and create the build folder: 
```
PS C:\Users\User\Projects> cd .\simple_vcpkg_library_application\
PS C:\Users\User\Projects\simple_vcpkg_library_application> mkdir build


    Directory: C:\Users\User\Projects\simple_vcpkg_library_application


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         9/18/2025  10:33 PM                build


PS C:\Users\User\Projects\simple_vcpkg_library_application>
```

### Change Directory to the build folder:
```
PS C:\Users\User\Projects\simple_vcpkg_library_application> cd .\build\
```

### Configure the project with CMake:
After changing directory to the build folder you created you will have CMake configure the project which will use [vcpkg manifest mode](https://learn.microsoft.com/en-us/vcpkg/concepts/manifest-mode) to build and install the dependent library. 
The command you will type is the following:
```
cmake -S .. -B . -DCMAKE_TOOLCHAIN_FILE="..\vcpkg\scripts\buildsystems\vcpkg.cmake" -G "Visual Studio 17 2022"
```
#### Description of this command:
1. `-S ..`
<br>This means that the source code is up 1 folder in the `C:\Users\User\Projects\simple_vcpkg_library_application` folder.
2. `-B .`  
This means to put the build output in the current folder.
3. `-DCMAKE_TOOLCHAIN_FILE="..\vcpkg\scripts\buildsystems\vcpkg.cmake"`  
Injects and integrates [vcpkg](https://github.com/Microsoft/vcpkg) scripts into CMake. Before your project's code configures vcpkg will look for `vcpkg.json` and `vcpkg-configuration.json` among other files in the source folder. It will process the settings in these files and attempt to install any dependencies needed. 

[[Description of CMake Configure]]

#### Here is that command in action:
```
PS C:\Users\User\Projects\simple_vcpkg_library_application\build>  cmake -S .. -B . -DCMAKE_TOOLCHAIN_FILE="..\vcpkg\scripts\buildsystems\vcpkg.cmake" -G "Visual Studio 17 2022"
-- Running vcpkg install
Detecting compiler hash for triplet x64-windows...
A suitable version of powershell-core was not found (required v7.2.24).
Downloading https://github.com/PowerShell/PowerShell/releases/download/v7.2.24/PowerShell-7.2.24-win-x64.zip -> PowerShell-7.2.24-win-x64.zip
Successfully downloaded PowerShell-7.2.24-win-x64.zip
Extracting powershell-core...
A suitable version of 7zip was not found (required v25.1.0).
Downloading https://github.com/ip7z/7zip/releases/download/25.01/7z2501.exe -> 7z2501.7z.exe
Successfully downloaded 7z2501.7z.exe
Extracting 7zip...
A suitable version of 7zr was not found (required v25.1.0).
Downloading https://github.com/ip7z/7zip/releases/download/25.01/7zr.exe -> 7d84fcad-7zr.exe
Successfully downloaded 7d84fcad-7zr.exe
Compiler found: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe
The following packages will be built and installed:
    simple-vcpkg-library:x64-windows@0.1.0 -- C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library
  * vcpkg-cmake:x64-windows@2024-04-23
  * vcpkg-cmake-config:x64-windows@2024-05-23
Additional packages (*) will be modified to complete this operation.
Restored 0 package(s) from C:\Users\User\AppData\Local\vcpkg\archives in 107 us. Use --debug to see more details.
Installing 1/3 vcpkg-cmake-config:x64-windows@2024-05-23...
Building vcpkg-cmake-config:x64-windows@2024-05-23...
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake-config_x64-windows/share/vcpkg-cmake-config/vcpkg_cmake_config_fixup.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake-config_x64-windows/share/vcpkg-cmake-config/vcpkg-port-config.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake-config_x64-windows/share/vcpkg-cmake-config/copyright
-- Skipping post-build validation due to VCPKG_POLICY_EMPTY_PACKAGE
Starting submission of vcpkg-cmake-config:x64-windows@2024-05-23 to 1 binary cache(s) in the background
Elapsed time to handle vcpkg-cmake-config:x64-windows: 61.6 ms
vcpkg-cmake-config:x64-windows package ABI: 89cbb12da4b0c4e933fb0c86f80748517199899cb9f8df434e23d76664b2e4ea
Installing 2/3 vcpkg-cmake:x64-windows@2024-04-23...
Building vcpkg-cmake:x64-windows@2024-04-23...
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg_cmake_configure.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg_cmake_build.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg_cmake_install.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg-port-config.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/copyright
-- Performing post-build validation
Starting submission of vcpkg-cmake:x64-windows@2024-04-23 to 1 binary cache(s) in the background
Elapsed time to handle vcpkg-cmake:x64-windows: 60.4 ms
vcpkg-cmake:x64-windows package ABI: f5688bf8494648149eb9697098b2b2c713098b10156f3161f6048a9d85a83497
Completed submission of vcpkg-cmake-config:x64-windows@2024-05-23 to 1 binary cache(s) in 33.1 ms
Installing 3/3 simple-vcpkg-library:x64-windows@0.1.0...
Building simple-vcpkg-library:x64-windows@0.1.0...
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library: info: installing overlay port from here
Downloading https://github.com/drescherjm/simple_vcpkg_library/archive/1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz -> drescherjm-simple_vcpkg_library-1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz
Successfully downloaded drescherjm-simple_vcpkg_library-1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz
-- Extracting source C:/Users/User/Projects/vcpkg/downloads/drescherjm-simple_vcpkg_library-1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz
-- Using source at C:/Users/User/Projects/vcpkg/buildtrees/simple-vcpkg-library/src/d0a4a0a13f-05d458d2ce.clean
-- Found external ninja('1.12.1').
-- Configuring x64-windows
-- Building x64-windows-dbg
-- Building x64-windows-rel
-- Building x64-windows-dbg
-- Building x64-windows-rel
-- Installing: C:/Users/User/Projects/vcpkg/packages/simple-vcpkg-library_x64-windows/share/simple-vcpkg-library/LICENSE
-- Performing post-build validation
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library\portfile.cmake: warning: ${CURRENT_PACKAGES_DIR}/debug/include should not exist. To suppress this message, add set(VCPKG_POLICY_ALLOW_DEBUG_INCLUDE enabled)
note: If this directory was created by a build system that does not allow installing headers in debug to be disabled, delete the duplicate directory with file(REMOVE_RECURSE "${CURRENT_PACKAGES_DIR}/debug/include")
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library\portfile.cmake: warning: the license is not installed to ${CURRENT_PACKAGES_DIR}/share/${PORT}/copyright . This can be fixed by adding a call to vcpkg_install_copyright. To suppress this message, add set(VCPKG_POLICY_SKIP_COPYRIGHT_CHECK enabled)
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library\portfile.cmake: note: Consider adding: vcpkg_install_copyright(FILE_LIST "${SOURCE_PATH}/LICENSE")
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library\portfile.cmake: warning: Found 2 post-build check problem(s). These are usually caused by bugs in portfile.cmake or the upstream build system. Please correct these before submitting this port to the curated registry.
Starting submission of simple-vcpkg-library:x64-windows@0.1.0 to 1 binary cache(s) in the background
Elapsed time to handle simple-vcpkg-library:x64-windows: 4.1 s
simple-vcpkg-library:x64-windows package ABI: 381cf2bf094f3792b3f3075a5a5ff60b89f56fe6b660a860571e4bdd7c2cb8bf
Installed contents are licensed to you by owners. Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Some packages did not declare an SPDX license. Check the `copyright` file for each package for more information about their licensing.
Packages installed in this vcpkg installation declare the following licenses:
MIT
simple-vcpkg-library provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(SimpleLibraryExample CONFIG REQUIRED)
  target_link_libraries(main PRIVATE LibEX::SimpleLibraryExample_LibB)

Completed submission of vcpkg-cmake:x64-windows@2024-04-23 to 1 binary cache(s) in 31.5 ms
Waiting for 1 remaining binary cache submissions...
Completed submission of simple-vcpkg-library:x64-windows@0.1.0 to 1 binary cache(s) in 24.9 ms (1/1)
All requested installations completed successfully in: 4.2 s
-- Running vcpkg install - done
-- Selecting Windows SDK version 10.0.26100.0 to target Windows 10.0.22621.
-- The C compiler identification is MSVC 19.44.35217.0
-- The CXX compiler identification is MSVC 19.44.35217.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done (19.8s)
-- Generating done (0.0s)
-- Build files have been written to: C:/Users/User/Projects/simple_vcpkg_library_application/build
PS C:\Users\User\Projects\simple_vcpkg_library_application\build>
```

### The project is ready to use:
If you get the `Build files have been written to: C:/Users/User/Projects/simple_vcpkg_library_application/build` part in the last step you are ready to open the project in Visual Studio. 