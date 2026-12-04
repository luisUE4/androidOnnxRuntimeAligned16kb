**ONNX Runtime Android 16KB Page-Aligned Native Libraries (arm64-v8a)

Precompiled native shared libraries (.so) for ONNX Runtime and ONNX Runtime Extensions targeting Android arm64-v8a, built with 16 KB memory page alignment (-Wl,-z,max-page-size=16384).

This repository is designed to help Android developers meet Google Play's 16 KB page size compatibility requirement for Android 15+ (API level 35+) devices without having to set up the complex C++ NDK toolchain locally.

**📦 Included Libraries (arm64-v8a)

File Name	Description	License
libonnxruntime.so	Main ONNX Runtime engine binary	MIT
libortextensions.so	ONNX Runtime Extensions C++ library	MIT
libonnxruntime_extensions4j_jni.so	ONNX Runtime Extensions JNI bridge	MIT
libc++_shared.so	Android NDK C++ STL shared library	Apache 2.0 with LLVM Exception

**Get the zip with the binaries from :
https://github.com/luisUE4/androidOnnxRuntimeAligned16kb/releases

**⚖️ License & Credits
•ONNX Runtime and ONNX Runtime Extensions are open-source projects created by Microsoft Corporation licensed under the MIT License.
•This repository contains recompiled binaries of those open-source libraries for 16KB page alignment compatibility.

