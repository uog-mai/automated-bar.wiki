## CMake

``` CMake``` is a build tool that allows scripting and management of managing includes, source files and compilation targets. In this project, it is used in conjunction with bash commands to determine the extension of the target **shared object** from the target architecture. 

## Travis-CI

```Travis-CI``` is a remote build testing tool. It is linked to this GitHub repo and the build and dependency instructions are defined in the ```.travis.yml``` file in the root of this repository. 

## Unit Tests

Unit test are performed on the separate classes using the ```gtest``` library and are performed on every new build (integrated in the ```CMake``` and ```Travis-CI``` also), thus every new commit will perform remote build and unit tests whilst still allowing you to work.