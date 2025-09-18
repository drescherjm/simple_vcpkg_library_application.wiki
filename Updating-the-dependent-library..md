### First Step:
After committing changes to a dependent library, you must edit its `portfile.cmake` file to use the updates in your project.

```
set(GIT_REF_of_library ad16a2e0ccaaaef0d06a9cb79bb16df8fe936c97)

vcpkg_from_github(
    OUT_SOURCE_PATH SOURCE_PATH
    REPO drescherjm/simple_vcpkg_library
    REF ${GIT_REF_of_library} 
    SHA512 0d528823cd6cbaafa786bc68aacd650edf945fc1c28fdcbc7a570b598ae8e87993cce3573a0ffeae28a5d15cefccf0e160ef51a209d674cfe4179faa278a4d94
	#Note: The SHA512 will need to change if you change the GIT_REF_of_library. The next CMake configure will fail and tell you
	#the new SHA512 code. Copy and paste the note: Actual  : SHA512 hash code above.
)

vcpkg_cmake_configure(
    SOURCE_PATH "${SOURCE_PATH}"
)

vcpkg_cmake_build()
vcpkg_cmake_install()

# Fixup cmake config locations and paths. This is essential for vcpkg to setup the SimpleLibraryExampleConfig.cmake file 
# and setup each configuration for multiconfig generators like Visual Studio 2022. 
# Remember that vcpkg builds the Debug and Release config then maps the other configs: MinSizeRel, RelWithDebInfo to
# use the binaries created for the Release config. 
vcpkg_cmake_config_fixup(PACKAGE_NAME SimpleLibraryExample CONFIG_PATH lib/cmake/SimpleLibraryExample)

# Install license into share/${PORT}/
file(INSTALL "${SOURCE_PATH}/LICENSE" DESTINATION "${CURRENT_PACKAGES_DIR}/share/${PORT}")
```

### Update the hash of the library:
The first change you need to make is to set the `GIT_REF_of_library` to the commit hash of the latest commit you made for the dependent library. 

Assuming you have a [command line git](https://git-scm.com/downloads) installed this can be as easy as:
```
PS C:\Users\User\Projects\simple_vcpkg_library> git rev-parse HEAD
1d050ed372fdb0374a272965a55375d0a4a0a13f
```

The output of this command is the hash code we need to use for the updated `GIT_REF_of_library` variable.

### Configure with CMake:
Then you go to the build folder for the application and have cmake configure again:

```
PS C:\Users\User\Projects\simple_vcpkg_library_application\build> cmake -S .. -B . -DCMAKE_TOOLCHAIN_FILE="..\vcpkg\scripts\buildsystems\vcpkg.cmake" -G "Visual Studio 17 2022"
-- Running vcpkg install
Detecting compiler hash for triplet x64-windows...
Compiler found: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe
The following packages will be rebuilt:
    simple-vcpkg-library:x64-windows@0.1.0 -- C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library
  * vcpkg-cmake:x64-windows@2024-04-23
  * vcpkg-cmake-config:x64-windows@2024-05-23
Additional packages (*) will be modified to complete this operation.
Restored 0 package(s) from C:\Users\User\AppData\Local\vcpkg\archives in 1.09 ms. Use --debug to see more details.
Removing 1/6 simple-vcpkg-library:x64-windows
Elapsed time to handle simple-vcpkg-library:x64-windows: 10.2 ms
Removing 2/6 vcpkg-cmake:x64-windows
Elapsed time to handle vcpkg-cmake:x64-windows: 7.84 ms
Removing 3/6 vcpkg-cmake-config:x64-windows
Elapsed time to handle vcpkg-cmake-config:x64-windows: 7.52 ms
Installing 4/6 vcpkg-cmake-config:x64-windows@2024-05-23...
Building vcpkg-cmake-config:x64-windows@2024-05-23...
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake-config_x64-windows/share/vcpkg-cmake-config/vcpkg_cmake_config_fixup.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake-config_x64-windows/share/vcpkg-cmake-config/vcpkg-port-config.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake-config_x64-windows/share/vcpkg-cmake-config/copyright
-- Skipping post-build validation due to VCPKG_POLICY_EMPTY_PACKAGE
Starting submission of vcpkg-cmake-config:x64-windows@2024-05-23 to 1 binary cache(s) in the background
Elapsed time to handle vcpkg-cmake-config:x64-windows: 47.8 ms
vcpkg-cmake-config:x64-windows package ABI: 4377f8756093b50abbd4a0ad4b1950ebd89aea58f528d7fbe3e3951f3d1f8358
Installing 5/6 vcpkg-cmake:x64-windows@2024-04-23...
Building vcpkg-cmake:x64-windows@2024-04-23...
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg_cmake_configure.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg_cmake_build.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg_cmake_install.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/vcpkg-port-config.cmake
-- Installing: C:/Users/User/Projects/vcpkg/packages/vcpkg-cmake_x64-windows/share/vcpkg-cmake/copyright
-- Performing post-build validation
Starting submission of vcpkg-cmake:x64-windows@2024-04-23 to 1 binary cache(s) in the background
Elapsed time to handle vcpkg-cmake:x64-windows: 62.8 ms
vcpkg-cmake:x64-windows package ABI: 89e4884bb315f188529b409b5439b0bc65549a68c2370d4a53edc280437b588d
Completed submission of vcpkg-cmake-config:x64-windows@2024-05-23 to 1 binary cache(s) in 28.9 ms
Installing 6/6 simple-vcpkg-library:x64-windows@0.1.0...
Building simple-vcpkg-library:x64-windows@0.1.0...
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library: info: installing overlay port from here
Downloading https://github.com/drescherjm/simple_vcpkg_library/archive/1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz -> drescherjm-simple_vcpkg_library-1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz
drescherjm-simple_vcpkg_library-1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz.6524.part: error: download from https://github.com/drescherjm/simple_vcpkg_library/archive/1d050ed372fdb0374a272965a55375d0a4a0a13f.tar.gz had an unexpected hash
note: Expected: ad5757f62b95b967625370bd098adb3d0a07b3e92f1ec803ae005c5e0a98cd2ffb6658fac18fb3cd3dd10ef951e5031652b35b8ec1cfafe4d03155bca4ae54f1
note: Actual  : 0d528823cd6cbaafa786bc68aacd650edf945fc1c28fdcbc7a570b598ae8e87993cce3573a0ffeae28a5d15cefccf0e160ef51a209d674cfe4179faa278a4d94
CMake Error at scripts/cmake/vcpkg_download_distfile.cmake:136 (message):
  Download failed, halting portfile.
Call Stack (most recent call first):
  scripts/cmake/vcpkg_from_github.cmake:120 (vcpkg_download_distfile)
  C:/Users/User/Projects/simple_vcpkg_library_application/vcpkg/ports/simple-vcpkg-library/portfile.cmake:3 (vcpkg_from_github)
  scripts/ports.cmake:206 (include)


error: building simple-vcpkg-library:x64-windows failed with: BUILD_FAILED
See https://learn.microsoft.com/vcpkg/troubleshoot/build-failures?WT.mc_id=vcpkg_inproduct_cli for more information.
Elapsed time to handle simple-vcpkg-library:x64-windows: 455 ms
Please ensure you're using the latest port files with `git pull` and `vcpkg update`.
Then check for known issues at:
  https://github.com/microsoft/vcpkg/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+simple-vcpkg-library
You can submit a new issue at:
  https://github.com/microsoft/vcpkg/issues/new?title=[simple-vcpkg-library]+Build+error+on+x64-windows&body=Copy%20issue%20body%20from%20C%3A%2FUsers%2FUser%2FProjects%2Fsimple_vcpkg_library_application%2Fbuild%2Fvcpkg_installed%2Fvcpkg%2Fissue_body.md
You can also submit an issue by running (GitHub CLI must be installed):
  "C:\Program Files\GitHub CLI\gh.exe" issue create -R microsoft/vcpkg --title "[simple-vcpkg-library] Build failure on x64-windows" --body-file C:/Users/User/Projects/simple_vcpkg_library_application/build/vcpkg_installed/vcpkg/issue_body.md
Completed submission of vcpkg-cmake:x64-windows@2024-04-23 to 1 binary cache(s) in 26.7 ms
-- Running vcpkg install - failed
CMake Error at C:/Users/User/Projects/vcpkg/scripts/buildsystems/vcpkg.cmake:941 (message):
  vcpkg install failed.  See logs for more information:
  C:\Users\User\Projects\simple_vcpkg_library_application\build\vcpkg-manifest-install.log
Call Stack (most recent call first):
  C:/Program Files/CMake/share/cmake-4.1/Modules/CMakeDetermineSystem.cmake:152 (include)
  CMakeLists.txt:6 (project)


-- Configuring incomplete, errors occurred!
```

### The build will fail: 
This is expected because the hash of your library's download has changed. Copy the SHA512 code that is listed in the log after **note: Actual  :** and paste that where the old hash is in the portfile.cmake. This goes just after **SHA512** make sure you put 1 space after SHA512 then paste the code replacing the old code.

### Configure with CMake again:

After you made change in the `portfile.cmake` from the above step and saved the file the reconfigure and it should work:
```
PS C:\Users\User\Projects\simple_vcpkg_library_application\build> cmake -S .. -B . -DCMAKE_TOOLCHAIN_FILE="..\vcpkg\scripts\buildsystems\vcpkg.cmake" -G "Visual Studio 17 2022"
-- Running vcpkg install
Detecting compiler hash for triplet x64-windows...
Compiler found: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.44.35207/bin/Hostx64/x64/cl.exe
The following packages are already installed:
  * vcpkg-cmake:x64-windows@2024-04-23
  * vcpkg-cmake-config:x64-windows@2024-05-23
The following packages will be built and installed:
    simple-vcpkg-library:x64-windows@0.1.0 -- C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library
Restored 0 package(s) from C:\Users\User\AppData\Local\vcpkg\archives in 1.91 ms. Use --debug to see more details.
Installing 1/1 simple-vcpkg-library:x64-windows@0.1.0...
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
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library\portfile.cmake: note: the following files are potential copyright files
C:\Users\User\Projects\vcpkg\buildtrees\simple-vcpkg-library: note: the files are relative to the build directory here
note: src/7271f13a6d-6c76c5ef54.clean/LICENSE
note: src/8c55e3598c-08ec9814f6.clean/LICENSE
note: src/a7fea078b4-08db5039da.clean/LICENSE
note: src/ccfec64032-167e8150c2.clean/LICENSE
note: src/d0a4a0a13f-05d458d2ce.clean/LICENSE
note: src/f8fe936c97-5882eda514.clean/LICENSE
note: src/fb4e6c48f2-4ceac6a32c.clean/LICENSE
C:\Users\User\Projects\simple_vcpkg_library_application\vcpkg/ports\simple-vcpkg-library\portfile.cmake: warning: Found 2 post-build check problem(s). These are usually caused by bugs in portfile.cmake or the upstream build system. Please correct these before submitting this port to the curated registry.
Starting submission of simple-vcpkg-library:x64-windows@0.1.0 to 1 binary cache(s) in the background
Elapsed time to handle simple-vcpkg-library:x64-windows: 3.5 s
simple-vcpkg-library:x64-windows package ABI: 29b40be2c5d8b435137ef6e1b64b225de0a83612ab9a89941338fd1c16fe58e8
Installed contents are licensed to you by owners. Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Some packages did not declare an SPDX license. Check the `copyright` file for each package for more information about their licensing.
simple-vcpkg-library provides CMake targets:

  # this is heuristically generated, and may not be correct
  find_package(SimpleLibraryExample CONFIG REQUIRED)
  target_link_libraries(main PRIVATE LibEX::SimpleLibraryExample_LibB)

Waiting for 1 remaining binary cache submissions...
Completed submission of simple-vcpkg-library:x64-windows@0.1.0 to 1 binary cache(s) in 22.2 ms (1/1)
All requested installations completed successfully in: 3.5 s
-- Running vcpkg install - done
-- Selecting Windows SDK version 10.0.26100.0 to target Windows 10.0.22621.
-- The C compiler identification is MSVC 19.44.35214.0
-- The CXX compiler identification is MSVC 19.44.35214.0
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
-- Configuring done (7.5s)
-- Generating done (0.1s)
-- Build files have been written to: C:/Users/User/Projects/simple_vcpkg_library_application/build
PS C:\Users\User\Projects\simple_vcpkg_library_application\build>
```

### Use the your project with the updated library:
At this point you can open the project in Visual Studio and build.