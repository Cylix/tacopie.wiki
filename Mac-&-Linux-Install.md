# Requirement
* C++11

# Compiling and installing
The library is based on `cmake` for the compilation. In order to build the library, follow these steps:

```bash
# Clone the project
git clone https://github.com/Cylix/tacopie.git
# Go inside the the project directory
cd tacopie
# Create a build directory and move into it
mkdir build && cd build
# Generate the Makefile using CMake
cmake ..
# Build the library
make
# Install the library
make install
```

Then, you just have to include `<tacopie/tacopie>` in your source files and link the `tacopie` library with your project.

# Customizing compilation and installation

Please refer to [this page of the wiki](https://github.com/Cylix/tacopie/wiki/Compilation-and-installation-options).