# Building Lamp
Building lamp is straight forward and should only require three commands.

## Build Requirements
### Libaries
- Vulkan
- GLFW
- PkgConfig
- Pugixml-dev
- libcurl4-openssl-dev

### System Requirements
- Zenity

### Compiler & Build
- C++ 17
- GCC
- ninja-build
- cmake

## Build Instructions

1. In an empty folder `git clone https://github.com/CHollingworth/Lamp.git` and enter that folder.
2. run `cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_MAKE_PROGRAM=ninja -G Ninja -S ./ -B ./Build` Once built you will have a new folder called build open this folder.
3.  Run `ninja` once finished lamp should be built and runnable as a program.
