The `simple_vcpkg_library_application/vckg.json` file configures vcpkg settings for the [simple_vcpkg_library_application](https://github.com/drescherjm/simple_vcpkg_library_application)

```json
{
  "name": "simple-vcpkg-library-application",
  "version-string": "0.1.0",
  "dependencies": [
    "simple-vcpkg-library"
  ]
}
```

The most important part of this is that it tells vcpkg that the current project is dependent on a project called `simple-vcpkg-library`