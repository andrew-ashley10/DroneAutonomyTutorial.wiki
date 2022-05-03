# Drone Hardware 

## Flight Controller
![](https://drive.google.com/file/d/1SWaVBrGqTL49HEeH5rDojojUMq25kKXI/view?usp=sharing)

The Pixracer R15 flight controller was chosen for this example because of its small size and large feature set. While the component is quite expensive ($200), the board has built in Wi-Fi which allows the operator to quickly change parameters and monitor the drone's state. It also has redundant IMU’s, a barometer, a magnometer, and interfaces for both the UART and I2C protocols allowing the connection of many other pieces of hardware. This flight controller runs the PX4 firmware which is compatible with essential packages for the project.

Component can be found [here](https://store.mrobotics.io/product-p/auav-pxrcr-r15-mr.htm)

## Flight Computer

The Raspberry Pi 4 with 4 GB of RAM was chosen for its processing power to size ratio and its higher than standard RAM configuration which was necessary for computer vision and control applications. 


## Power Distribution Board

The board that will be used to distribute power to the components of the drone is a Matek PDB-HEX. This is a small PCB that includes ESC power/signal pads, a current sensor, current scale and voltage dividers. It can take a 6-60 Volt battery and supply 60 amps continuously or 100 amps for a burst. The board also provides voltage output at 5V, 9V or 12V for powering accessories. 

## Motors

The motors that will be used on the drone will be a Racerstar Fire Edition 2500VK brushless motor. It takes a voltage of 11.1V to 22.2V and each will be individually driven by an ESC.


## Receiver and Transmitter

The communication between the base station and the drone will be handled using the FrSky receiver and transmitter. In the beginning of the project this system will be used to control the drone with some different commands such as waypoints.

## Electronic Speed Controllers(ESCs)

The ESC that will be used is a 30 Amp, 3 to 5S LiPo battery. It has a steady current of 30A and a peak current of 40A. One will drive each of the motors and they will take in signals from the flight controller.

## GPS Module

## Monocular Color Camera

The 8-megapixel Raspberry Pi camera will be used for the subject tracking portion of this example due to its proprietary camera interface that is optimized for this camera and computer pairing.  The image from the camera will be analyzed using computer vision algorithms, like the HOGDescriptor described in 5.4.2. This will enable the flight controller to decide on how to accurately drive the motors so that the object can be tracked.

## Stereo Camera

## Frame


# Autopilot Firmware

## PX4

## Ardupilot

