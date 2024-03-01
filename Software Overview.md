## 3. Software Overview 
### Optimizations
---
####  First Python Version
  In the image processing process, the MiDaS model, which is successful in single camera and 2D images, was used. There is an example written in Python programming language for depth estimation with the Ibai Gorordo MiDAS depth model. This example targets Android and iPhone devices. [31] As a result of testing this example on the device we used in the project, it was seen that the program worked with 0.33 FPS. In other words, it can only calculate the depth of one image every 3 seconds. For this reason, it was first planned to translate the code verbatim from the Python programming language into a higher performance language.
  C++ programming language is widely used in embedded software work. It is especially powerful in memory management and real-time work. Considering the features that cannot be realized in Python programming language, such as preventing images from being copied in memory and parallelizing the code, it was decided to rewrite it in C++.

#### First Try in C++

If the code was translated and rewritten in C++ verbatim, the FPS rate increased to 0.4. However, this performance increase was below expectations. The reason for this was that the libraries used in the project were written in C and C++ and the Python language was already calling these ready-made functions. For this reason, it was decided to make C++-specific optimizations.

#### Paralelizing the Model

The algorithm targeted in the first solution tried to increase performance is as follows. In this method, the image is fragmented and the references of the image are distributed to 4 models working in parallel. In this way, it was expected that the image would be processed simultaneously and a higher performance would be achieved.

**Before Paralelization:**

![](media/Paralelization.png)

**After Paralelization:**

![](media/AfterParalelization.png)

However, contrary to expectations, the performance has decreased in the Python version as well. The biggest reason for this is that the model is reactivated for a visual part of it.
   Later investigations revealed that Tensorflow Lite was a parameter used for parallelization in itself. This system offers a similar solution that we developed. Unlike our solution, the model is created once and this model is divided into all visual parts.

```cpp
    interpreter->SetNumThreads(thread_num);
```
It has been observed that performance increases when this solution is used. Depth measurement can be done 2.3 times per second.

[**The Midas Class Source Code**](lib/midas_cpp/)

#### Image Capture

Midas can process the image on the device as desired. However, there is a disruption in the processed images. The images captured on the camera are reported to Midas late, which causes depth calculations on old images and creates problems.
The reason for this was that in the tests, the system where the OpenCV librarytook the image from the camera and processed the image was on the same thread.During the image processing process, OpenCV accumulates the captured images andthen gives one of the waiting images when the image processing is completed.While this problem may not be seen on devices with a powerful GPU, it can beencountered in embedded systems where the processor power is smaller. Toprevent OpenCV's visual queue from getting clogged while processing images, themethod shown below was applied.

![](media/ImageCapture.png)

To solve this problem, camera shooting and image processing processes were divided into different threads and image processing was performed asynchronously. The fact that the image capture from the camera and the image processing work independently of each other prevents the camera from accumulating images and ensures that the image processing process starts from the last captured image in real time.

The processing of the asynchronous function can be seen in the given software. The response of the function sent to run in parallel with std::future can be received after a while.

```cpp
/* ... */
auto boundFunction = std::bind(&MidasDepthEstimator::estimateDepth, &depth, std::placeholders::_1);
bool fut_status = true;
std::future<cv::Mat> fut;
while (true) {
    cap >> frame;
    cv::rotate(frame, frame, cv::ROTATE_90_CLOCKWISE);
    if (fut_status) {
        // asenkron islemi baslat
        fut = std::async(std::launch::async, boundFunction, std::ref(frame));
        fut_status = false;
    }
    if (is_ready(fut)) {
        // goruntu isleme tamamlandi
        fut_status = true;
        depth_img = fut.get();
  }
/* iletisim kodu ...*/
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
In this way, the disruption in the image processing process has been largely eliminated and the vehicle has no problems while moving.

**Final main() function**
TODO add main code

### Image Processing
---
The next stage after depth map construction is the decision algorithm. The purpose of this algorithm is to recognize objects in a certain proximity and react according to whether those objects are on the right or left.

In the image in figure below, when a certain color limit (masking) is applied to the depth image, we obtain the black-and-white image on the left. At the same time, it can detect which side the shape is located within the rectangular area in the picture. 

![](media/2024-02-07%2012-04-40-f001880.png)

In the decision algorithm, the image was first reduced and grayscaled to speed up the process. After masking, thresholding was applied to the image.

The image was then divided into two parts vertically down the middle. Pixels passing the threshold on both sides were counted. If the left side is greater than the right side, the direction is determined as left, and if the right side is greater than the left side, the direction is determined as right. If the pixel value above the threshold on both sides is equal or absent, the direction is not determined.

## 2. Faced Constrains

In Figure 4.4.3.1 and Figure 4.4.3.2, the device can easily create a depth map. However, the weak point of this algorithm is the details. As you can see in Figure 5.1.1.1, it can only display a keyboard image as a rectangle without detecting its keys. This is because the MiDAS learned model used is simpler (using fewer neurons). Currently, more advanced models of MiDAS are available and open source, but the device we use can only handle the lowest of these models (with the fewest neurons).From here we can conclude that the model we use can only detect simple shapes or similar ones.

![](media/Details.png)

Another situation encountered is that this depth map is referenced according to the image. In other words, it makes close or distant estimates based on the objects in the picture, and this is not the same as actual distance measurements. The picture in Figure 5.1.1.2 shows the depth map of the upper part of the box very close, that is, in yellow. However, in the picture in Figure 5.1.1.3, taken by pointing the camera only downwards, it shows that the box is far away, that is, it is painted in dark colors. Accordingly, in order to make an approximate estimate of the vehicle to be built, we have to make the ground a reference by looking down the camera.

![](media/Reference.png)
![](media/Reference2.png)

