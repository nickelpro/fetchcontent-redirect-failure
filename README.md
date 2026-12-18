# FetchContent redirect failure

`find_package(Foo)` triggers FetchContent via `OVERRIDE_FIND_PACKAGE`.
The project uses `write_basic_package_version_file()` to supply version
`1.0` in `CMAKE_FIND_PACKAGE_REDIRECTS_DIR`. FetchContent keeps that
version file and generates the redirect config. The local `prefix/`
directory contains a compatible version-2 CMake config and no CPS file.

```sh
cmake -S . -B build-config
```

FetchContent adds `Foo`, but the redirect is rejected. Config mode continues
searching and loads `prefix/lib/cmake/Foo/FooConfig.cmake`. Relevant output:

```text
-- Added Foo from FetchContent
-- Loaded FooConfig.cmake from the fallback prefix
-- Foo versions considered: 1.0;1.0;2
```

With a CMake build that supports `PACKAGE_INFO`, run:

```sh
cmake -S . -B build-package-info -DLOOKUP_MODE=PACKAGE_INFO
```

The same redirect is rejected, but `PACKAGE_INFO` skips the fallback CMake
config. Configure fails because there is no suitable CPS file.
