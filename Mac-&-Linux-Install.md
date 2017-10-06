# Requirement
This library currently uses C++11.

It has the following depencies:
-   [Boost Multiprecision](https://github.com/boostorg/multiprecision) *expected to be already installed on your system*
-   [C++ Requests](https://github.com/whoshuu/cpr) *built by ourselves*
-   [JSON For Modern C++](https://github.com/nlohmann/json) *built by ourselves*
-   [Keccak Code Package](https://github.com/gvanas/KeccakCodePackage) *built by ourselves*

# Compiling and installing
The library is based on `cmake` for the compilation. In order to build the library, follow these steps:

```bash
# Clone the project
git clone --recursive https://github.com/thibault-martinez/iota.lib.cpp.git
# Go inside the project directory
cd iota.lib.cpp
# Get dependencies submodule
git submodule init && git submodule update
# Create a build directory and move into it
mkdir build && cd build
# Generate the Makefile using CMake
cmake .. -DCMAKE_BUILD_TYPE=Release
# Build the library
make
# Install the library
make install
```

Then, you just have to include `<iota/iota>` in your source files and link the `iota` library with your project.

# Customizing compilation and installation

Please refer to [this page of the wiki](https://github.com/thibault-martinez/iota.lib.cpp/Compilation-and-installation-options).
