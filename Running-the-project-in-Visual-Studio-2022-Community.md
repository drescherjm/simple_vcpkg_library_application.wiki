## First I suggest to enable file extensions in File Explorer:
It's not essential however it may avoid some confusion in the future as a c++ developer. 
<br>[[Turn off hidden file extensions in Windows File explorer.]]

## Now open File Explorer
Open File Explorer and Change Directory to your build folder you created for this project.

<img width="1249" height="702" alt="image" src="https://github.com/user-attachments/assets/4a5cc84b-499f-4b81-a244-92e0a9017e12" />

## Open the project:

Double click on the simple_vcpkg_application.sln file to open it in Visual Studio 2022 Community.

<img width="1242" height="702" alt="image" src="https://github.com/user-attachments/assets/baa22885-815b-460e-81ec-b4739ca1d4ef" />

## The ALL_BUILD project:
By default for all CMake based projects you will have an ***ALL_BUILD*** project and when you first open your solution file this project will be the default or ***startup project***
<img width="1238" height="878" alt="image" src="https://github.com/user-attachments/assets/00d222b8-1dc1-4512-b08d-a12b5470ce76" />

This project is there to allow an easy way to build all projects in the solution except ones that are specifically set to be excluded from ALL_BUILD. 

## Problem with ALL_BUILD:

If you left the this project (or what CMake calls a target) the default and attempted to debug or run in the IDE you will be greeted with an error message that is understandable for more experienced users but can confuse users who haven't seen this:
 
<img width="412" height="185" alt="image" src="https://github.com/user-attachments/assets/1c914f1e-f003-4ec9-ae71-8a30fadcfb18" />

The message basically says that the executable for ALL_BUILD can't be found. Since ALL_BUILD isn't an executable the message is correct. The solution here is to switch the default Startup Project to the executable.

## Switch the Startup Project in Solution Explorer:

To fix this we need to set simple_vcpkg_library_application as the startup project. First we open Solution Explorer. By default it will be in a tabbed interface in the right most pane however the user can change the default. In that case you can press ***Ctrl-Alt-L*** or navigate to the View menu and click on "Solution Explorer"

<img width="528" height="805" alt="image" src="https://github.com/user-attachments/assets/237d1724-d04d-4d9b-b216-cde83696752c" />

Right click on ***simple_vcpkg_library_application*** and click "Set as Startup Project"

## Now you can debug:

At this point you should be able to debug or run the application in either of the configuratons:
<img width="1125" height="828" alt="image" src="https://github.com/user-attachments/assets/909f0ce7-3144-4780-ba8a-39a42d47a5a9" />
