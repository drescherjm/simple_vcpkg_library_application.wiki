After you change the dependent library, commit its code to your repository to use the updated library in the dependent project you need to edit the portfile.cmake file for the dependent library. 

```
set(GIT_REF_of_library 1d050ed372fdb0374a272965a55375d0a4a0a13f)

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

The first change you need to make is to set the `GIT_REF_of_library` to the commit hash of the latest commit you made for the dependent library. 

Assuming you have a command line git installed this can be as easy as:
```
PS C:\Users\User\Projects\simple_vcpkg_library> git rev-parse HEAD
1d050ed372fdb0374a272965a55375d0a4a0a13f
```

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