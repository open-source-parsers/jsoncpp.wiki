MinGW build
-----------
**jsoncpp** is now a pre-compiled package in a MinGW release (the w64 fork).
* https://github.com/Alexpux/MINGW-packages/pull/422
* https://github.com/Alexpux/MINGW-packages
* http://mingw-w64.sourceforge.net/
* http://www.mingw.org/

Others
------
* Debian ships with **jsoncpp**.
* [Cinder](https://github.com/cinder/Cinder) includes **jsoncpp**.
* [HackerRank](https://hackerrank.com) makes **jsoncpp** available in its [C++ environment](https://www.hackerrank.com/environment).
* Chromium [includes jsoncpp](https://chromium.googlesource.com/external/github.com/open-source-parsers/jsoncpp/). It uses the `0.y.z` branch because, though it uses a C++11 compiler, it [does not provide the C++11 library features](https://chromium-cpp.appspot.com/).

Comparisons
-----------
* https://blog.thousandeyes.com/efficiency-comparison-c-json-libraries/
  * JsonCpp is not built for efficiency, but it does pretty well.