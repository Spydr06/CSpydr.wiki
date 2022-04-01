Currently, CSpydr is only available for Linux, of course you can still use CSpydr via [WSL](https://docs.microsoft.com/en-us/windows/wsl/) on Windows!
At the moment building and installation is done via CMake from source. 

First, install the dependencies listed below using your preferred package manager:
```
gnu binutils, gcc, cmake, make, json-c
```

To build CSpydr on your computer enter these following commands in a terminal:

```bash
git clone https://github.com/spydr06/cspydr.git
cd ./cspydr
```
```bash
cmake .
make
```

To install CSpydr with all of its components (cspc - The CSpydr Compiler and the CSpydr Standard Library), enter this command (needs root privileges):
```bash
make install
```

------

Next: [3 - Hello World](https://github.com/Spydr06/CSpydr/wiki/3---Hello-World)