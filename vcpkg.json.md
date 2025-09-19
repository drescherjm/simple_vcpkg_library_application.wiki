The `vckg.json` file configures vcpkg settings. 

```json
{
  "name": "simple-vcpkg-library-application",
  "version-string": "0.1.0",
  "dependencies": [
    "simple-vcpkg-library"
  ]
}
```

The main part of this is that it tells vcpkg that the current project is dependent on a project called `simple-vcpkg-library`