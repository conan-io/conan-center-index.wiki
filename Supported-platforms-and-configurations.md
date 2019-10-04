- For a **C++** library (with ``shared`` option) the system is generating **106** binary packages.
- For a **pure C** library (with ``shared`` option but without ``compiler.libcxx``) the system generates **90** binary packages.


## Windows

- Visual Studio versions 2015, 2017 and 2019
- Release (MT/MD) and Debug (MTd, MDd)
- Architectures: x86_64
- Shared/Static (option “shared” in the recipe when available)


## Linux

- GCC versions 4.9, 5, 6, 7, 8, 9
- Clang versions 3.9, 4.0, 5.0, 6.0, 7.0, 8.0
- Libstdc++, Libstdc++11 (When C++) and Libc++ (When clang and c++)
- Architectures: x86_64
- Shared/Static (option “shared” in the recipe when available)


## OSX

- Apple-clang versions 9.1, 10.0, 11.0 (three latest versions, we will rotate the older when a new compiler version is released)
- Architectures: x86_64
- Shared/Static (option “shared” in the recipe when available)
