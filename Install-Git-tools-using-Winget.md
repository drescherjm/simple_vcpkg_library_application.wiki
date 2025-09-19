Open an Administrative PowerShell or Terminal(Admin) then type the following command:
```
PS C:\Users\User> winget install GitHub.GitHubDesktop GitHub.cli Git.Git
(1/3) Found GitHub Desktop [GitHub.GitHubDesktop] Version 3.5.2
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://desktop.githubusercontent.com/releases/3.5.2-14087268/GitHubDesktopSetup-x64.exe
  ██████████████████████████████   169 MB /  169 MB
Successfully verified installer hash
Starting package install...
Successfully installed

(2/3) Found GitHub CLI [GitHub.cli] Version 2.79.0
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://github.com/cli/cli/releases/download/v2.79.0/gh_2.79.0_windows_amd64.msi
  ██████████████████████████████  17.4 MB / 17.4 MB
Successfully verified installer hash
Starting package install...
Successfully installed

(3/3) Found Git [Git.Git] Version 2.51.0
This application is licensed to you by its owner.
Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
Downloading https://github.com/git-for-windows/git/releases/download/v2.51.0.windows.1/Git-2.51.0-64-bit.exe
  ██████████████████████████████  61.7 MB / 61.7 MB
Successfully verified installer hash
Starting package install...
Successfully installed

PS C:\Users\User>
```

### After Installation close and restart your PowerShell.
If you don't do this the command line utilities may not be available in your PATH.
