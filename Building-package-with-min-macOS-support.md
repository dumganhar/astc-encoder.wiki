```bash
mkdir build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../ -DASTCENC_PACKAGE=universal .. -DCMAKE_VERBOSE_MAKEFILE=ON -DCMAKE_OSX_DEPLOYMENT_TARGET=10.13
make install package -j8
```

```bash
otool -l ./Source/astcenc   | grep -A5 -B1 -m1 "LC_VERSION_MIN_MACOSX"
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

