# Compiling CarGame from source
If your binary is not working on your system, you can compile it yourself.

The language is C++. Your compiler must be compatible with C++11 to compile game.

## Dependencies
Dependencies for CarGame (v0.1 beta) are:
* SFML (2.4.2 or later, download from [this page](https://sfml-dev.org))
* HackerMan Util (1.0 or later, included)

In Beta 0.2 another dependence will be CarGameUI (included). It also has SFML as dependence.

## Creating project
1. First download source code from Github (in "Releases" or by `git clone https://github.com/sppmacd/CarGame`)
1. Download dependency archive from "Releases" (file cargame-deps-<version>.zip)
1. Create new project in your IDE. 
1. Configure SFML - [https://www.sfml-dev.org/tutorials/2.5/#getting-started]()
1. Add hmUtil library directories (headers in deps/hmUtil/include, binaries in deps/hmUtil/lib). You can [compile hmUtil from source](Compiling_hmUtil_from_source) (also included), the libraries are compiled with:
    * GCC x86_64-7.2.0-release-win32-seh-rt_v5-rev0 (MINGW64) - 64 bit
    * GCC i686-8.1.0-win32-dwarf-rt_v6-rev0 (MINGW32) - 32 bit
(like official compilation of CG)

## Linking libraries in IDEs:
* [Code::Blocks](https://www.google.com/search?q=code+blocks+adding+libraries)
* [Visual Studio](https://www.google.com/search?q=visual+studio+adding+libraries)
