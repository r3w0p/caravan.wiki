# Building


## Windows

- Install [CMake](https://cmake.org/).
- Use [WinLibs](https://winlibs.com/) for building.


### Setup

Go to `caravan` project.

```
cd Path\To\caravan\
```

Use CMake to create `build` directory.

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