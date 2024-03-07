## Library Versions and Directory Structure

| Library               | Version |
| ---------------- | ------- |
| TensorFlow Lite| v2.12.0 |
| OpenCV             |  v4.6.0  |
| CppLinuxSerial  | v2.7.1  |

The directory structure:

```
.
├── CMakeLists.txt
├── lib
│   ├── CppLinuxSerial ( Optional )
│   ├── object_detection
│   ├── flatbuffers_include
│   │   └── flatbuffers
│   ├── midas_cpp
│   ├── tensorflow_include
│   └── tensorflow_src
├── opencv_example
└── ...
```

## TensorFlow Lite
Trained model importer to run interference of MiDaS.

The library can be included by compiling it from the source. The steps are available at [Source File](https://github.com/tensorflow/tensorflow). 
The library provides build tool solutions with CMake and Bazel. For more information check out the official [documentation](https://www.tensorflow.org/lite/guide).

**The compilation on the device is not recommended due to its low power. Prefer compiling with cross-compilation through a more powerful machine.**

The CMake installation may cause some problems, use Bazel in such cases. There is also a docker image available to provide a simpler development at [here](https://hub.docker.com/r/tensorflow/tensorflow/).  The image includes Bazel and Tensorflow source code. 

After compilation, move the directory to your device and include CMake as a shared library. For more information check out the [the cross-compilation documentation](https://www.tensorflow.org/lite/guide/build_cmake_arm).

### Preparing Headers for The TensorFlow Lite

>You can find a shared library in `bazel-bin/tensorflow lite/libtensorflowlite.so`.
>
>Currently, there is no straightforward way to extract all header files needed, so you must include all header files in `tensorflow/lite/` from the TensorFlow repository. Additionally, you will need header files from FlatBuffers and Abseil. *[ From  TensorFlow Lite for ARM boards](https://www.tensorflow.org/lite/guide/build_arm)*

A script is available [here](source2include.sh) to automate header file extraction from the source.

Clone the flatbuffer repository to include their header files. 
```bash
$ git clone https://github.com/google/flatbuffers.git # FlatBuffer Repository
```
Place the include directory alongside the project.

## OpenCV

OpenCV provides features such as camera capture and image processing.  The library is available at most Debian-based distributions through apt as of December 2023.

```bash
$ sudo apt install libopencv-dev
```
The library is also available as a source. Check out the [documentation](https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html) to compile from the source.

## CppLinuxSerial
CppLinuxSerial is an open-source serial port library for USB communication between Raspberry Pi and Arduino.

Follow the installation process from it's [source code](https://github.com/gbmhunter/CppLinuxSerial).

After the installation, place the libraries as shown on the directory tree.

### Execute The Program

Note: The application requires a display server to run which can be accessed via Remote Desktop or a plugged monitor. Comment the *cv::imshow(...)* lines to run headless. 

Make the build directory.
```bash
$ mkdir build
$ cd build
```
Compile 
```bash
$ cmake ..
$ make
$ cd ..
```
 Make the binary executable.
```bash
$ sudo chmod +x build/opencv_example/opencv_example
```
Run the program.
```bash
$ sudo ./build/opencv_example/opencv_example # Requires privileges to access the camera
```
