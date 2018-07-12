This repository exists to support Travis-CI building using an older version of the Android NDK.

Travis-CI supports projects that use the Android SDK, and that SDK's sdkmanager supports downloading an "ndk-bundle" which is a full installation of the Android NDK.   However the sdkmanager only supports downloading the _latest_ NDK, not a specified older revision.

Glslang builds currently want to target an NDK of version r13b since the CMake support in https://github.com/taka-no-me/android-cmake does not support newer versions of the NDK.  For further details, see 
https://github.com/KhronosGroup/glslang/pull/1440