Libraries are located in the `lib/` directory of this repository.

Doxygen generated documentation can be found [here](https://alxhoff.github.io/FreeRTOS-Emulator/).

The following libraries are coming with the emulator:

- [**AsyncIO**](AsyncIO)
- [**FreeRTOS Kernel**](FreeRTOS-Kernel)
- [**Gfx**](Gfx)
- [**Trace**](Trace)

When adding additional libraries, also update the related entries in the `CMakeLists.txt` file before running `cmake ..` from the `build` directory.