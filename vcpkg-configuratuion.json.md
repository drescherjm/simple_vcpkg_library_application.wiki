```
{
  "overlay-ports": [
    "vcpkg/ports"
  ],
  "overlay-triplets": [
    "vcpkg/triplets"
  ]
}
```

In this file I told vcpkg to look in the `./vcpkg/ports` folder for any overlay ports. The . is relative to the root CMakeLists.txt file used for the project.

The second setting about ./vcpkg/triplets although not currently used since there is no ./vcpkg/triplets folder it can be used to change the default build settings. For example on linux the default is to create a static library with the vcpkg `x64-linux`triplet. You could put a file like this [x64-linux.cmake](https://github.com/drescherjm/Qt_vcpkg_manifest_example/blob/main/vcpkg/triplets/x64-linux.cmake) in that folder and it would cause the default to create .so files.