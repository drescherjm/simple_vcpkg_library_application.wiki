## Before we get started:

The first thing to note is the naming convention for the dependency was made to `simple-vcpkg-library` and not `simple_vcpkg_library` I had to do this because using underscores is not legal in naming a port. [vcpkg issue discussing the use of underscores](https://github.com/microsoft/vcpkg/issues/12816)

## Folder Location:
As mentioned in [[vcpkg-configuration.json]] and [[local port overlay]] the `./vcpkg/ports` folder contains the overlay ports for this project. Well actually the one and only overlay port which is the one for simple-vcpkg-library. 

## Files in the port overlay for simple-vcpkg-library:
Any port needs at least 2 files. The 2 files are `vcpkg.json` and `portfile.cmake` 

## A look at ./vcpkg/ports/simple-vcpkg-library/vcpkg.json:
```json
{
  "name": "simple-vcpkg-library",
  "version": "0.1.0",
  "description": "This repository creates a very simple test library that simple_vcpkg_library_test_application will consume using vcpkg in manifest mode.",
  "homepage": "https://github.com/drescherjm/simple_vcpkg_library",
  "dependencies": [
    "vcpkg-cmake",
    "vcpkg-cmake-config"
  ]
}
```

The 2 dependencies listed are needed for commands specified in the [[portfile.cmake for simple-vcpkg-library]]

