## The `recipes` folder

This repository has a [recipes](https://github.com/conan-io/conan-center-index/tree/master/recipes) that contains a subfolder for each library. 
The recipes for all the different versions of the same library will be in the same recipe folder, e.g:

```
.
+-- recipes
|   +-- zlib
|       +-- 1.2.8
|           +-- conanfile.py
|           +-- test_package
|       +-- 1.2.11
|           +-- conanfile.py
|           +-- test_package
```

## Adding a library

### 1. Create the folder

- **1 version => 1 recipe**

   You only need to create a folder named as the version and put inside the recipe and the test package:

```
.
+-- recipes
|   +-- zlib
|       +-- 1.2.8
|           +-- conanfile.py
|           +-- test_package

```

   This approach is followed when the recipes change significantly between different versions, so reusing the recipe is not worth it.

- **N versions => 1 recipe**
  
   Create a folder named `all` (just a convention) and put the recipe there.
   You need also to create a `config.yml` file to declare the versions to support. e.g:

```
.
+-- recipes
|   +-- mylibrary
|       +-- all
|           +-- conanfile.py
|           +-- test_package
        +-- config.yml

```

**config.yml** file
```
versions:
  1.1.0:
    folder: all
  1.1.1:
    folder: all
  1.1.2:
    folder: all
```


- **N versions => M recipes**

   This is the same approach than the previous one, you can use one recipe for a range of versions and a different one for another range of versions. Create the `config.yml` file and declare the folder for each version.

### 2. Create the conanfile.py and `test_package`

    In the folder/s created in the previous step, you have to create the `conanfile.py` and a [test_package](https://docs.conan.io/en/latest/creating_packages/getting_started.html#the-test-package-folder) folder.

### 3. Create the `conandata.yml`

   In the same directory than the `conanfile.py`, create a file named `conandata.yml`. This file has to be used in the recipe to indicate the origins of the source code. It must have an entry for each version, indicating the `url` for downloading the source code and a checksum.

```
sources:
  1.1.0:
    url: "https://www.url.org/source/mylib-1.0.0.tar.gz"
    sha256: "8c48baf3babe0d505d16cfc0cf272589c66d3624264098213db0fb00034728e9"
  1.1.1:
    url: "https://www.url.org/source/mylib-1.0.1.tar.gz"
    sha256: "15b6393c20030aab02c8e2fe0243cb1d1d18062f6c095d67bca91871dc7f324a"
```

You must specify one or more checksums, being also valid `md5`, `sha1` or `sha256`.
If your sources are on GitHub, you can copy the link of the "Download ZIP" located in the "Clone or download" repository, make sure you are in the correct branch or TAG.

Then in your `conanfile.py` method, it has to be used to download the sources:

```
 def source(self):
     tools.get(**self.conan_data["sources"][self.version])
```


