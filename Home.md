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
    * [Toggleset](#Toggleset)
    * [POD IO](#POD-IO)
    * [Hashes](#Hashes)
    * [Misc](#Misc)
  * [Spike Maths Library (SML)](#Spike-Maths-Library-SML)
  * [Debug logger](#Debug-logger)
  * [Memory System](#Memory-System)
  * [File Accessor](#File-Accessor)
  * [IO Comp](#IO-Comp)
  * [Asset Importer](#Asset-Importer)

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

Some smaller libraries are header only, these are only present where splitting into a header-source configuration would be unnecessary.

### Timer

The Timer library involves a timer class, allowing users to start and stop a stopwatch, returning the time since start in any of nanoseconds, microseconds, milliseconds or seconds. The most common use-cases include code profiling or delta-time calculation.

### Error

The Error library houses a basic error struct, holding a code value and an optional message for context. The Error struct can be used for more elegant error handling with added optional context on errors, making debugging easier when such bugs do not cause program failure. The Error struct can be used alongside `std::error_code`, should a user wish to make use of this. As for the library's error codes enum, this holds all common error types I could think of when it comes to 3D software and games, however this may be expanded as needed.

### Flagset

The Flagset is a simple wrapper over an integral type defined by the user. The Flagset allows a user to split the integral into SPLITS chunks of bits. This can be used to stack flags atop one-another. For instance, if a class or struct has multiple bools as flags, these may be housed in a Flagset holding `uint8_t`, reducing the memory footprint. Equally, if a class or struct uses multiple enum flags, depending on the size / used bits for the max value, these may be packed into a flagset to reduce the memory footprint.

### Toggleset

The toggleset is similar to the flagset in that it is a wrapper around a unsinged integral value, a `uint64_t` to be precise. The toggle set differs in functionality, whereby the toggle sets bits may be accessed via index or string key. Upon setting a value via index or key, all other values are set to 0, or false. 

### POD IO

The PodIO library is a simple helper for testing if a struct is a pod, writing and reading a POD to/from file and zero-initialising a POD.
This is useful on serialising structs to file in one call, such as for file metadata while providing security checks to ensure the desired write/read does so on a POD.

### Hashes

The Hashes header is a simple header providing access to fnv1a hash functions, returning both 32 and 64 bit hash values, with both runtime and compile time variants. One use of this within the spike engine was to provide a unique identifier for different built-in on custom components based on their name.

### Misc

There are some smaller or more simple headers within spike, primarily being aliases or slight modifications/extensions to other classes/containers/systems.

## Spike Maths Library (SML)

Spike Maths Library (SML) is a mathematics library for 3D software, made to be familiar to individuals used to using 3D maths in common game engines. SML makes use of member and static functions, making code easier to reason about from a glance. 

SML includes common data types for 3D applications, including vectors, quaternions, matrices and miscellaneous types, including rays, bounding box/sphere and a frustum.

## Debug logger

The Debugl library is a simple logging system, whereby users may log simple messages, warnings or errors to both a log queue and/or to a log file on their system. 

The logs automatically acquire the source location (C++ 20) from their callsite, with errors automatically logging with their source file and line number within the message.

The log calls use formatted strings using Composite Formatting from `std::format`, ensuring logging is as simple as possible when tackling complex logs requiring variables.

## Memory System

The memory system library contains various memory allocators for use within your programs. These allocators include both isolated and manager dependent variants.

The allocators included are Linear (Arena / Bump), Stack, Pool and Dynamic pool.
The first three are self explanatory if you know memory management. However, the dynamic pool allocator is a wrapper around the pool allocator, enabling dynamic growth through management of a dynamically growing list of pool allocators. This allocator would be ideal when storing large amounts of objects that must undergo fast iteration and may be created / destroyed frequently at runtime.

## File Accessor

The fileacc library contains some helper functions to use when reading/writing to/from file. Including read/write wrappers around basic data and strings, file header parsers to allow for file versioning and file magics, allowing users to parse file version and type for use in e.g. a custom asset system.

The fileacc library also includes a wrapper around `yaml-cpp`, reducing the required headers while providing all needed functionality and allowing users to add custom serialise-able types to the `YAMLData` class (granted the user adds a valid encoder / decoder within the source file for the library).

## IO Comp

The iocomp library acts as a unified callsite for compression/decompression using zlib, zstd and lz4 (WIP), including compress/decompress methods and compress/decompress to/from file too.

## Asset Importer

The assetimp library is currently the heaviest library, enabling users to import texture, mesh and shader assets from various file types, currently supporting: obj, gltf/glb, fbx, all common image types, hdr and gltf files.

Shader files require explicit region syntax within a single gltf file to enable successful import and type identification, this syntax is outlined in `aishader.h` alongside the documentation for the asset importer.
