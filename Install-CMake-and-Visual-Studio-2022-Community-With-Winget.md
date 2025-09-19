```
PS C:\Users\User> winget install Microsoft.VisualStudio.2022.Community Kitware.CMake
(1/2) Found Visual Studio Community 2022 [Microsoft.VisualStudio.2022.Community] Version 17.14.13
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://download.visualstudio.microsoft.com/download/pr/89ee1303-1ba2-4f66-b07c-5099983fd1e4/e6cba8694921232100e326289f25bf5aec7c42bf7481f929753bd24472843842/vs_Community.exe
  ██████████████████████████████  4.25 MB / 4.25 MB
Successfully verified installer hash
Starting package install...
Successfully installed

(2/2) Found CMake [Kitware.CMake] Version 4.1.1
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://github.com/Kitware/CMake/releases/download/v4.1.1/cmake-4.1.1-windows-x86_64.msi
  ██████████████████████████████  33.5 MB / 33.5 MB
Successfully verified installer hash
Starting package install...
Successfully installed

PS C:\Users\User>
```

## Modify Visual Studio Community 2022:

From the start menu run ***Visual Studio Installer***

When the window opens it should show that you have ***Visual Studio Community 2022*** installed. If it asks you apply an update. After that is finished click the ***Modify*** button next to Visual Studio.

<img width="891" height="312" alt="image" src="https://github.com/user-attachments/assets/b4331d97-22eb-4343-83e8-ec21a8b553d5" />

### Then click the checkbox next to ***Desktop development with C++***
<img width="1230" height="626" alt="image" src="https://github.com/user-attachments/assets/76037961-5c17-4513-89dd-375282968f6e" />

### Start the install of the C++ compiler:
Press ***Modify*** in the bottom right hand corner and accept the UAC prompt.

### The Installer will download and install:
<img width="850" height="217" alt="image" src="https://github.com/user-attachments/assets/8259d538-cd50-4b50-a54e-26ef49880169" />

### When the install is finished:
It will return to this screen when its finished. 
<img width="849" height="194" alt="image" src="https://github.com/user-attachments/assets/266e8565-6876-4cf4-b4d1-50da5eed3ec7" />

### All done!
You can close the installer at this point and you will not need to use it any more for the example project from this repository. 
