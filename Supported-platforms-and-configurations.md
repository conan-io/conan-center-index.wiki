- For a **C++** library (with ``"shared"`` option) the system is generating **130** binary packages.
- For a **pure C** library (with ``"shared"`` option but without ``compiler.libcxx``) the system generates **110** binary packages.
- A package is also generated for those recipes with the `"header_only"` option.

## Windows

- Visual Studio versions 2015, 2017 (15.9.19+28307.1000) and 2019 (16.4.4+29728.190)
- Release (MT/MD) and Debug (MTd, MDd)
- Architectures: x86_64
- Shared/Static (option “shared” in the recipe when available)

## Linux

- GCC versions 4.9, 5, 6, 7, 8, 9
- Clang versions 3.9, 4.0, 5.0, 6.0, 7.0, 8, 9
- Libstdc++, Libstdc++11 (When C++) and Libc++ (When clang and c++)
- Architectures: x86_64
- Shared/Static (option ``"shared"`` in the recipe when available)

## OSX

- Apple-clang versions 9.1, 10.0, 11.0 (three latest versions, we will rotate the older when a new compiler version is released)
- Architectures: x86_64
- Shared/Static (option ``"shared"`` in the recipe when available)
