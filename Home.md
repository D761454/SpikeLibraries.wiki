Welcome to the SpikeLibraries wiki!

This page and the Wiki as a whole are here to provide info on each library in-depth, allowing you to gauge each libraries functionality and uses, alongside how to incorporate or use each library in your code. Each Library will have documentation on its API, alongside some additional examples of how to use each function.

# Index
* [General](#General)
  * [Manually building the libraries](#Manually-building-the-libraries)
  * [Community](#Community)
  * [Third-Party Requirements](#Third-Party-Requirements)
* [Libraries](#Libraries)
  * [Header only](#Header-only)
    * [Timer](#Timer)
    * [Error](#Error)
    * [Flagset](#Flagset)
    * [POD IO](#POD-IO)
    * [Misc](#Misc)
  * [Spike Maths Library (SML)](#Spike-Maths-Library-SML)
  * [Debug logger](#Debug-logger)
  * [Memory System](#Memory-System)
  * [File Accessor](#File-Accessor)
  * [IO Comp](#IO-Comp)
  * [Asset Importer](#Asset-Importer)
* [Miscellaneous](#Miscellaneous)

# General
## Manually building the libraries

Spike Libraries makes use of [CMake](https://cmake.org/), allowing users to bring their own build systems to build the libraries themselves should the release binaries not work or a user wishes to modify the library. All libraries should work on windows, linux and mac systems on x64 and arm architecture. Due to the scarcity of x86/32-bit systems nowadays, the libraries are not created with x86 architecture in mind. However, many of the libraries should still work on these systems, granted the user build them themselves.

## Community

It is recommended to use [GitHub Issues](https://github.com/D761454/SpikeLibraries/issues) for most things, including feature requests, bug reports, feedback, etc. It is highly likely a topic has already been discussed or looked into already.

Should you wish to provide support, check the [Help](https://github.com/D761454/SpikeLibraries/wiki/Help) page for more info.

## Third-Party Requirements

Some of the libraries make use of external libraries during the build stage. This can be seen in-cases such as the [IO Comp](#IO-Comp) library, making use of [zlib](https://github.com/madler/zlib) and [zstd](https://github.com/meta/zstd) within the compress/decompress methods. These external includes should be gathered by CMake if they are present on GitHub. For non-gatherable includes, a pre-processor definition within the project will be used to cut out dependant portions, ensuring the project may still be built or viewed, only lacking some functionality.

All external includes are explicitly housed within the cpp files of the library, ensuring users do not need the external headers when using the built library with their own code.

# Libraries
## Header only
### Timer

### Error

### Flagset

### POD IO

### Misc

## Spike Maths Library (SML)

## Debug logger

## Memory System

## File Accessor

## IO Comp

## Asset Importer

# Miscellaneous