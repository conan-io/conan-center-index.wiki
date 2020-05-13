### [13-May-2020 - 09:47 CEST](https://github.com/conan-io/c3i_jenkins/pull/195)
Internal:
- [refact] Simplify around ComputePackageID and CreatePackage
- [refact] No need to pass 'winTmpPath' everywhere

External:
- Move the 'retryIze' call inside the scope of the node (Might improve [#1020](https://github.com/conan-io/conan-center-index/issues/1020))
