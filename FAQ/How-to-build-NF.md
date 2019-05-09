
## Get the Sources:

git clone https://github.com/ketoo/NoahGameFrame.git

or

svn checkout https://github.com/ketoo/NoahGameFrame


## Dependencies

- libevent 2.0.22
- easylogging++ 9.80
- mysql++ 3.2.2
- google protobuf 3.6
- redis-cpp-client 
- Theron 6.00.01

## IF YOU CAN NOT BUILD THE DEPENDENCIES THEN PLEASE RUN THE CMDS BELOW TO SET UP THE ENVIRONMENT:

* sudo apt-get g++
* sudo apt-get cmake
* sudo apt-get install automake
* sudo apt-get install zip unzip

## Supported Compilers

* GCC >= 4.8 (**Tested in Ubuntu 15.04**)
* MSVC >= VS2015 (**Tested in Win7/10**)

## Build and Install
### MSVC >= 2015

1. Git pull all source
2. Open the solution: **NoahFrame.sln**, build FileProcessTool project
3. Run **GenerateConfigXML.bat** to generate configuration files
4. Open the solution: **NoahFrame.sln**
5. Build the solution(if u build failed, please build again(not rebuild))
6. Run the binary file by **_Out/rund.bat**

### CMake(Linux) ---- please use administrator(or sudo) to do these:
1. Git pull all source
2. Install cmake[>= 3.1] please choose options for installing: **Add CMake to the system PATH for all users and restart your computer**
3. Install VS2015 or gcc[>= 4.8]
4. Run **Dependencies/build_dep.sh**
5. Run **install4cmake.bat** or **install4cmake.sh** to build NF
6. Run the binary file by **_Out/rund.bat** or **_Out/rund.sh**



############

###If you meet an error like below--- Theron###
```
Detected build differences between Theron library and user code
Client: 6.00.64bit.64bytes.gcc.cpp11.posix.unhandled.build
Library: 6.00.64bit.64bytes.gcc.debug.cpp11.posix.alloc.unhandled.build
FAIL in Include/Theron/DefaultAllocator.h (283): DefaultAllocator detected memory leaks
    NFPluginLoader_d: Include/Theron/Assert.h:148: void Theron::Detail::Fail(const char*, unsigned int, const char*): Assertion `false’ failed
```
it is mostly because the Makefile does not distinguish between the debug and release build when it comes to object files (all `.o` files are build in the `.objs` directory). Using two different folders for the build of each debug and release can help here:
```
OBJDIR_DEBUG_X64 = .objs_d
OBJDIR_RELEASE_X64 = .objs_r

###If you meet an error like below--- libevent###
```

```