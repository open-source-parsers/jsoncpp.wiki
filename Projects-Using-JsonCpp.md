# Projects Using JsonCpp

## Package Managers & Distributions

**jsoncpp** is available in many package managers and distributions:

* **MinGW-w64**: pre-compiled package available.
  * <https://github.com/Alexpux/MINGW-packages>
  * <http://mingw-w64.sourceforge.net/>
* **Debian**: [libjsoncpp-dev](https://packages.debian.org/stretch/libjsoncpp-dev)
* **Ubuntu**: [libjsoncpp-dev](http://packages.ubuntu.com/wily/libjsoncpp-dev)

## Known Integrations

* [Cinder](https://github.com/cinder/Cinder) includes **jsoncpp**.
* [HackerRank](https://hackerrank.com) makes **jsoncpp** available in its [C++ environment](https://www.hackerrank.com/environment).
* [Chromium](https://chromium.googlesource.com/external/github.com/open-source-parsers/jsoncpp/) includes **jsoncpp**. It uses the latest version of the library for limited use cases, such as supporting the [Open Screen](https://chromium.googlesource.com/openscreen/) library.

## Comparisons

JsonCpp is built primarily for reliability, comment preservation, and broad compatibility rather than pure efficiency, but it performs reasonably well.

If you need maximum speed or modern C++ paradigms, consider these excellent alternatives:

* **[nlohmann/json](https://github.com/nlohmann/json)**: A modern C++ JSON library with a highly intuitive, STL-like API.
* **[simdjson](https://github.com/simdjson/simdjson)**: An incredibly fast JSON parser that utilizes SIMD instructions to parse gigabytes of JSON per second.
* **[gason](https://github.com/vivkin/gason)**: A lightweight and very fast JSON parser for C++.
