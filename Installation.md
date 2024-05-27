# Download

Download the latest copy of the game from [Releases](https://github.com/r3w0p/caravan/releases).

# Build

## Windows

1. Install [CMake](https://cmake.org/).
2. Use [WinLibs](https://winlibs.com/) for building.
3. Download source code from the [latest release](https://github.com/r3w0p/caravan/releases).
3. Go to `caravan` project.

```
cd Path\To\caravan\
```

4. Use CMake to create `build` directory.

```
cmake -S . -B build -G Ninja -D CMAKE_C_COMPILER=gcc -D CMAKE_CXX_COMPILER=g++ -DCMAKE_BUILD_TYPE=Release
```


### Create Executable

Build `caravan.exe` executable.

```
cmake --build build --config Release --target caravan
```

The executable can be found at: `build/src/caravan.exe`


### Testing

Build `tests.exe` executable.

```
cmake --build build --config Release --target tests
```

Run tests.

```
cd build
ctest
```