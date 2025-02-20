## How to make a package for mac with min version os support

```bash

mkdir build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../ -DASTCENC_PACKAGE=universal .. -DCMAKE_VERBOSE_MAKEFILE=ON -DCMAKE_OSX_DEPLOYMENT_TARGET=10.13
make install package -j8
```

The distribution package is `astcenc-4.6.1-macos-universal.zip`, `4.6.1` is the current version code.

## Checking the min version of the binary

```bash
# x86_64 min version is 10.13
otool -l ./Source/astcenc   | grep -A5 -B1 -m1 "LC_VERSION_MIN_MACOSX" 
# arm64 min version is 11.0
otool -l ./Source/astcenc   | grep -A5 -B1 -m1 "LC_BUILD_VERSION"
```

The output should be: 
```
Load command 9
      cmd LC_VERSION_MIN_MACOSX
  cmdsize 16
  version 10.13
      sdk 14.0
Load command 10
      cmd LC_SOURCE_VERSION
```

