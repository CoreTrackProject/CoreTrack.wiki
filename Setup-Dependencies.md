Currently all dependencies needed to build coretrack are handled through a packagemanger
called vcpkg.

But some dependencies need to be installed on your system in order to successfully install
all dependencies in vcpkg.
 - Cuda above 9.1 (because of build errors with Visual Studio 2017)
 - Vulkan SDK

