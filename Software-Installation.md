## Library Versions and Directory Structure

| Library         | Version |
| --------------- | ------- |
| TensorFlow Lite | v2.12.0 |
| OpenCV          | v4.6.0  |
| CppLinuxSerial  | v2.7.1  |

Here how the directory tree should look like:

```
.
├── CMakeLists.txt
├── lib
│   ├── CppLinuxSerial ( Optional )
│   │   └── ...
│   ├── object_detection
│   │   ├── object_detection.h
│   │   ├── object_detection.cpp
│   │   └── CMakeLists.txt
│   ├── flatbuffers_include
│   │   └── flatbuffers
│   │       └── ...
│   ├── midas_cpp
│   │   ├── CMakeLists.txt
│   │   ├── midas.cpp
│   │   └── midas.h
│   ├── tensorflow_include
│   │   └── ...
│   └── tensorflow_src
│       └── ...
├── ArduinoSerial
│   └── ArduinoSerial.ino 
├── opencv_example
│   ├── CMakeLists.txt
│   ├── models
│   │   └── midasModel.tflite
│   └── opencv_example.cpp
└── README.md
```

## TensorFlow Lite

Trained model importer to run interference of MiDaS.

To include the library, you only can compile it by [Source File](https://github.com/tensorflow/tensorflow). According to [TensorFlow Lite Documentation](https://www.tensorflow.org/lite/guide), currently can be compiled by CMake and Bazel. I do not recommend doing it in the device itself, you can cross-compile instead. Also, the CMake installation has some problems, so Bazel is the only choice. You can simply pull [the Docker TensorFlow Image](https://hub.docker.com/r/tensorflow/tensorflow/). It comes with installed Bazel and a downloaded Tensorflow source file. After compiling, move the compiled directory to your device then you will able to include to CMake as a shared library.

Here is [the Cross-compile Documentation](https://www.tensorflow.org/lite/guide/build_cmake_arm).

### Preparing Headers for The TensorFlow Lite

>You can find a shared library in: bazel-bin/tensorflow/lite/libtensorflowlite.so.
>
>Currently, there is no straightforward way to extract all header files needed, so you must include all header files in tensorflow/lite/ from the TensorFlow repository. Additionally, you will need header files from FlatBuffers and Abseil.

*[- From  TensorFlow Lite for ARM boards](https://www.tensorflow.org/lite/guide/build_arm)*

To extract all header files from the source I added [the script](source2include.sh) that does exactly it.

After, you need to clone the flatbuffer repository to include their header files too. We need only the include directory in the flatbufffer source file, 

```bash

$ git clone https://github.com/google/flatbuffers.git # FlatBuffer Repository
```

Then place the include directory alongside the project.

## OpenCV

Library for camera capture and image processing. Currently (11.12.2023), you can simply install dynamic libraries from apt:

```bash
$ sudo apt install libopencv-dev
```

In another way, you can also compile it from the source. Here the [documentation](https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html)

## CppLinuxSerial

Open source serial port library, nessecary for USB communication between Raspberry Pi and Arduino.

Follow the intallation process from It`s [source code]().

After successful installation place the libraries as shown on the directory tree.

### Execute The Program

Note: You must execute it with GUI (Accessing via Remote Desktop or with monitor). Otherwise, you must comment the *cv::imshow(...)* lines.

Make the build directory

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

 Make the binary executable

```bash
$ sudo chmod +x build/opencv_example/opencv_example
```

Now execute

```bash
$ sudo ./build/opencv_example/opencv_example # Here you should use sudo to able to access the camera.
```
