## Optimizations

###  First Python Version
   The image processing with the Midas model is known as successful for single-camera and 2D images. There is an example written in Python programming language for depth estimation, [Ibai Gorordo`s MiDAS depth estimation](https://github.com/ibaiGorordo/Midasv2_1_small-TFLite-Inference). This example targets Android and iPhone devices. As a result of testing this example on the Raspberry Pi we used in the project, it was seen that the program worked with ~0.33 FPS. In other words, it can only calculate the depth of one image every 3 seconds. For this reason, it was first planned to translate the code verbatim from the Python programming language into a higher-performance language.

  C++ programming language is widely used in embedded software work. It is especially powerful in memory management and real-time work. Considering the features that cannot be realized in Python programming language, such as preventing images from being copied in memory and parallelizing the code, it was decided to rewrite it in C++.

### First Try in C++

When the code was translated and rewritten in C++ verbatim, the FPS rate increased to 0.4. However, this performance increase was below expectations. The reason for this was that the libraries used in the project were written in C and C++ and the Python language was already using these ready-made functions by itself. Further, it was decided to make specific optimizations.

### Parallelizing the Model

 In this method, the image is fragmented and the references of the image are distributed to 4 models working in parallel. In this way, it was expected that the image would be processed simultaneously and a higher performance would be achieved.

**Before Parallelization:**

![](media/Paralelization.png)

**After Parallelization:**

![](media/AfterParalelization.png)

However, contrary to expectations, the performance has decreased from the Python version as well. The biggest reason for this is that the model is reactivated for a part of an image.

  Later investigations revealed that Tensorflow Lite has a parameter used for parallelization in itself. This system offers a similar solution that we tried to develop. Unlike our solution, the model is created once and this model is divided into parts on its own.

```cpp
    interpreter->SetNumThreads(thread_num);
```

When this solution is used, it has been observed that performance increases. Depth measurement can be done approximately 2.3 times per second.

[**To the Midas Class Source Code**](https://github.com/KozhaAkhmet/depth-car/lib/midas_cpp/)

### Image Capture

After successfully achieving to process images on the device, a latency problem was discovered. Since the images were not in sync with the image processing, the device was calculating the depths of the older images.

The reason for this was that the system where the OpenCV library took the image from the camera and processed the image was on the same thread. During the image processing, OpenCV accumulates the captured images and then gives one of the waiting images when the image processing is completed. While this problem may not be seen on devices with a powerful GPU, it can be countered in embedded systems where the processor power is smaller. To prevent OpenCV's visual queue from getting clogged while processing images, the method shown below was applied.

![](media/ImageCapture.png)

To solve this problem, camera capture and image processing were divided into different threads and processing was performed asynchronously. The fact that the image capture from the camera and the image processing work independently of each other prevents the camera from accumulating images and ensures that the image processing starts from the last captured image in real time.

The processing of the asynchronous function can be seen in the given software. The response of the function sent to run in parallel with std::future, which can be received after a while.

```cpp
/* ... */
auto boundFunction = std::bind(&MidasDepthEstimator::estimateDepth, &depth, std::placeholders::_1);
bool fut_status = true;
std::future<cv::Mat> fut;
while (true) {
    cap >> frame;
    cv::rotate(frame, frame, cv::ROTATE_90_CLOCKWISE);
    if (fut_status) {
        // Beginning to async
        fut = std::async(std::launch::async, boundFunction, std::ref(frame));
        fut_status = false;
    }
    if (is_ready(fut)) {
        // Image capture complete. Processing the image...
        fut_status = true;
        depth_img = fut.get();
  }
/* Communitacion Code ...*/
}
/* ... */
```

The is_ready function shows whether the variable in the future format is filled by another asynchronous operation. The std::future.get function is a synchronous function, which causes it to block the loop until the response is received when this function is called. To prevent this, it is checked with is_ready.

```cpp
template <typename R>
bool is_ready(std::future<R> const& f) {
   return f.wait_for(std::chrono::seconds(0)) == std::future_status::ready;
}
```
In this way, the disruption in the image processing latency has been largely eliminated.

[**To the main() Function Source Code**](https://github.com/KozhaAkhmet/depth-car/opencv_example/opencv_example.cpp)


## Image Processing

The next stage after depth map construction is the detection algorithm. The purpose of this algorithm is to recognize objects in a certain proximity and react according to whether those objects are on the right or left.

In the image in the figure below, when a certain color limit (masking) is applied to the depth image, we obtain the black-and-white image on the left. At the same time, it can detect which side the shape is located within the rectangular area in the picture. 

![](media/2024-02-07%2012-04-40-f001880.png)

The image was then divided into two parts vertically down the middle. Pixels passing the threshold on both sides were counted. If the left side is greater than the right side, the direction is determined as left, and if the right side is greater than the left side, the direction is determined as right. If the pixel value above the threshold on both sides is equal or absent, the direction is not determined or just "none".

## Faced Constraints

In the examples, you can see that the device can easily create a depth map. However, the weak point of this algorithm is the details. As you can see in figure below, it can only display a keyboard image as a rectangle without detecting its keys. This is because used MiDAS learned model is much more simpler or we can say have less neurons. Currently, more advanced models of MiDAS are available and open source, but the Raspberry Pi 4 we use, can only handle the lowest of these models.From here we can conclude that the model can only detect simple shapes or similar ones.

![](media/Details.png)

Another situation encountered is that this depth map is referenced according to the image. In other words, it makes close or distant estimates based on the objects in the picture, and this is not the same as actual distance measurements. The figure below shows that the depth map of the upper part of the box is very close (Painted in yellow). However, in the picture in the figure above, taken by pointing the camera only downwards, it shows that the box is far away (painted in dark colors). Accordingly, we have to make the ground as a reference by looking down the camera.

![](media/Reference.png)
![](media/Reference2.png)


## Arduino 
### Arduino Libraries

The Arduino is connected to the motor driver module. It uses various external libraries to manage this driver and communicate with the Raspberry Pi. These are AFMotor and ArduinoJson libraries.

  AFMotor library is a [driver library](https://reference.arduino.cc/reference/en/libraries/l293d/) prepared for the L293D DC motor driver circuit. [The ArduinoJson](https://arduinojson.org/) library provides JSON serialization and deserialization functions.

### Communication of Raspberry Pi and Arduino

The devices are connected and communicating with each other. The Raspberry Pi sends the movements to Arduino unidirectionally. This communication is done via UART protocol over the serial port.

UART is a serial communication protocol that enables data communication between computers, microcontrollers and other digital devices.

The following values are selected for UART communication between devices:
| Baud Rate | Data Bit | Parity Bit | Stop Bit | Timeout |
|-----------|----------|------------|----------|---------|
| 9600      | 8        | 0          | 1        | -1      |

UART messages containing movements are sent with messages in JSON format written in ASCII. The reason for using JSON is its prevalence and readability. Since it is in plain text format, JSON strings can be easily created by just using std::streams in C++ language.

  Similarly, JSON messages can be made meaningful by Arduino with a 3rd party library.

### Message Type

Our message prepared in JSON format consists of direction and speed values. These values indicate the expected movement from the motor driver circuit.
  The code block below shows the message-sending function on the Raspberry Pi side.

```cpp
void send_to_port(mn::CppLinuxSerial::SerialPort& serPort, const DETECTION_POS& pos) {
   std::string data;
   if (pos == DETECTION_POS::LEFT) {
       data = "{\"direction\":\"d\",\"speed\":120}"; // Turn Right
   } else if (pos == DETECTION_POS::RIGHT) {
       data = "{\"direction\":\"a\",\"speed\":120}"; // Turn Left
   } else if (pos == DETECTION_POS::NONE) {
       data = "{\"direction\":\"p\",\"speed\":120}"; // Stop
   }
   serPort.Write(data);
}
```

### Arduino Driving Algorithm

A finite state machine-like system is used in Arduino movements. It constantly changes its direction according to the "direction" keyword in the received message.

```cpp
 if (Serial.available() > 0) {
       static StaticJsonDocument<50> json_doc;
       const auto serial_data = deserializeJson(json_doc, Serial);
       String c = json_doc["direction"];
       target_steps_speed = json_doc["steps_permillis"];
       if (c.equals("w")) {
           forward();
       } else if (c.equals("s")) {
           backward();
       } else if (c.equals("a")) {
           turn_left();
       } else if (c.equals("d")) {
           turn_right();
       } else if (c.equals("p")) {
           stop();
       }
   }
```
After the direction is determined, separate values are sent to the motors connected to the four wheels of the vehicle.
  AF_DCMotor objects representing wheels are kept in a four-element array. Each routing function uses a for loop for each wheel.
  The function that enables the vehicle to turn left is given below.

```cpp
void turn_left() {
   for (int i = 0; i < 4; i++) {
       motor[i].setSpeed(motor_speed[i]);
       if (i % 2 == 1)
           motor[i].run(BACKWARD);
       else
           motor[i].run(FORWARD);
   }
}
```

[**To The Arduino Source Code**](https://github.com/KozhaAkhmet/depth-car/ArduinoSerial/)

## My Opinion and What`s Next?

I had so much fun by working on this project. The most exciting was to work in between software and hardware. Also, combining divergent areas in a simplest way was very good too.

But, working on every aspect have it downsides as well. Some of them was implementing PID for DC motor with encoders. I worked on it and it came out successful on single motor but not for all. I had tried to reach relevant professors to work on it. At the end i had not much time left.

For this particular idea, there is "speed" parameter in JSON data. Currently, it stays unused.

Also, there was an idea to use only one power supply. Unfortunately, it ends up in the same way.

These problems are simple in reality but different in itself. You can try to add these ones.

I had thing that was more budget problem like,
- Using external GPU or TPU. 
- Using NVIDIA Jetson instead of Raspberry
- More reliable motors, DC motors with encoders, brushless motors etc.
- Wide view camera or lenses.

