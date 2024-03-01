Welcome to the depth-estimation-car wiki!

## About the Project
 Autonomous Car with the Monocular depth estimation by using MiDAS, TensorFlow Lite and OpenCV on The Raspberry Pi 4. All in C++.

I highly recommend to check the preparations of Midas Depth estimation first. I have explained the installation of dependencies for estimation. They are available in [another repository](). 

The detection here, is a simple algorithm. It extracts particular layer from the calculated estimation and become a binary image. Then by counting the pixels of the right and left robot makes the decision to go right or left.

In this project my goal was to achieve simplest and fastest as possible solutions but only with C++. This is my bachelor's graduation project **"Making an Autonomous Car with Depth Estimation"**.  

## Hardware

| Device          | Additional Information                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Raspberry Pi 4  | It calculates the depth estimation                                                                                        |
| Web(USB) Camera | To capture images. Any usb camera is suitable                                                                             |
| Arduino UNO     | It waits for estimation results. It sends command to motor driver.                                                        |
| Power Supply    | I have used seperate power supplies. 15 W power bank for Raspberry Pi. 3x 18650 li-ion battery for Arduino and DC motors. |
| Chasis          | All the parts are mounted on 4 wheel drive car kit.                                                                       |
| Motor Driver    | L293D arduino motor driver shield                                                                                         |
| DC Motors       | Comes with 4 wheel drive kit.                                                                                             |

TODO add connection scheme or image
