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

### Configure the project with CMake:

```

