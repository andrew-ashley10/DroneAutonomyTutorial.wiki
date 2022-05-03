# Drone Hardware 

## Flight Controller
![pixracer](https://user-images.githubusercontent.com/71530565/166500005-3a9ab097-da2c-43b5-9eac-21a7c179c318.jpeg)

The Pixracer R15 flight controller was chosen for this example because of its small size and large feature set. While the component is quite expensive ($200), the board has built in Wi-Fi which allows the operator to quickly change parameters and monitor the drone's state. It also has redundant IMU’s, a barometer, a magnometer, and interfaces for both the UART and I2C protocols allowing the connection of many other pieces of hardware. This flight controller runs the PX4 firmware which is compatible with essential packages for the project.

The Pixracer comes with a power module that is connected in series between the power delivery board and the LiPo battery that supplies it power during flight. 

Component can be found [here](https://store.mrobotics.io/product-p/auav-pxrcr-r15-mr.htm)

## Flight Computer
![71IOISwSYZL _AC_SL1400_](https://user-images.githubusercontent.com/71530565/166500314-7bc19505-8bb0-462e-ab67-28dc39fe2e35.jpg)


The Raspberry Pi 4 with 4 GB of RAM was chosen for its processing power to size ratio and its higher than standard RAM configuration which was necessary for computer vision and control applications. 

Component can be found [here](https://www.raspberrypi.com/products/)

## Power Distribution Board

The board that will be used to distribute power to the components of the drone is a Matek PDB-HEX. This is a small PCB that includes ESC power/signal pads, a current sensor, current scale and voltage dividers. It can take a 6-60 Volt battery and supply 60 amps continuously or 100 amps for a burst. The board also provides voltage output at 5V, 9V or 12V for powering accessories. 

Component can be found [here](https://www.getfpv.com/matek-pdb-hex-2-12s-pdb-w-bec.html)

## Motors

The motors that will be used on the drone will be a Racerstar Fire Edition 2500VK brushless motor. It takes a voltage of 11.1V to 22.2V and each will be individually driven by an ESC.

Component can be found [here](https://usa.banggood.com/4X-Racerstar-Racing-Edition-2205-BR2205-2300KV-2-4S-Brushless-Motor-For-QAV250-ZMR250-RC-Drone-FPV-Racing-p-1066837.html?utm_source=googleshopping&utm_medium=cpc_organic&gmcCountry=US&utm_content=minha&utm_campaign=minha-usg-pc&currency=USD&cur_warehouse=CN&createTmp=1&utm_source=googleshopping&utm_medium=cpc_us&utm_content=nolan&utm_campaign=aceng-pla-usa-all3-20220402-nolan&ad_id=513001116163&gclid=Cj0KCQjwpcOTBhCZARIsAEAYLuWiuOiXy6zDF18XOZ3h8eZpwmK7xF7HsW3tAXrOGporiVkmRDlsBuQaAh0hEALw_wcB)

## Receiver and Transmitter

The communication between the base station and the drone will be handled using the FrSky receiver and transmitter. In the beginning of the project this system will be used to control the drone with some different commands such as waypoints.

Component can be found [here](https://www.getfpv.com/frsky-r-xsr-2-4ghz-16ch-accst-micro-receiver-w-s-bus-cppm.html?afid=aVlOV0hBdmd6THc9&in-stock=1&gclid=Cj0KCQjwpcOTBhCZARIsAEAYLuWsOEZ9-8mN1Fk-tbbz00qjTavcIPsNY6KSqLbWqxjYghgkriCE60MaAv9bEALw_wcB)

## Electronic Speed Controllers(ESCs)

The ESC that will be used is a 30 Amp part from Lumenier. It has a steady current of 30A and a peak current of 40A. One will drive each of the motors and they will take in signals from the flight controller.

Component can be found [here](https://www.getfpv.com/lumenier-30a-blheli-s-esc-opto-2-4s.html?afid=aVlOV0hBdmd6THc9&in-stock=1&gclid=Cj0KCQjwpcOTBhCZARIsAEAYLuUaO2kdJmT5j_xrk8JdX4aqTINstW_YWcLBQh2lA_mJSPlWS1m3FuAaAi7_EALw_wcB)

## GPS Module

The HolyBro Pixhawk 4 GPS module was chosen due to it being purpose-built for the pixhawk/pixracer family.

Component can be found [here](https://usa.banggood.com/HolyBro-Pixhawk-4-M8N-GPS-Module-with-Compass-LED-Indicator-for-Pixhawk-4-Flight-Controller-p-1325628.html?utm_source=googleshopping&utm_medium=cpc_organic&gmcCountry=US&utm_content=minha&utm_campaign=minha-usg-pc&currency=USD&cur_warehouse=CN&createTmp=1&utm_source=googleshopping&utm_medium=cpc_us&utm_content=nolan&utm_campaign=aceng-pla-usa-all3-20220402-nolan&ad_id=513001116163&gclid=Cj0KCQjwpcOTBhCZARIsAEAYLuV6a4B5FCoEJjRHHm1u5h7sHRasy67xCKmWTBiwHi-9uNVf7FUvarQaAnuREALw_wcB)

## Monocular Color Camera

The 8-megapixel Raspberry Pi camera will be used for the subject tracking portion of this example due to its proprietary camera interface that is optimized for this camera and computer pairing.  The image from the camera will be analyzed using computer vision algorithms, like those described [here]. LINK TO OTHER PAGE

Component can be found [here](https://www.raspberrypi.com/products/camera-module-v2/)

## Stereo Camera

![intel_82635d435idk5p_realsense_depth_camera_d435i_1566996660_1495418](https://user-images.githubusercontent.com/71530565/166500716-f4c87d96-eb8b-4988-bbcd-651d8d4b7e53.jpg)

The Intel RealSense Depth Camera D435i was chosen as the main input to the perception stack described later on this wiki. 

Specs and component can be found [here](https://www.bhphotovideo.com/c/product/1495418-REG/intel_82635d435idk5p_realsense_depth_camera_d435i.html/?ap=y&ap=y&smp=y&smp=y&lsft=BI%3A514&gclid=Cj0KCQjwpcOTBhCZARIsAEAYLuW1PLUjcx2mDtFJW0a0FQNIverGNA-cOIoK-tIDjAg_F1_AHUcwBmwaArxIEALw_wcB)

## Frame

The frame choice for building a small-form factor test platform like the one in this example can be relatively arbitrary. A 6" Dead Cat style racing drone frame was used as the structural base for the vehicle and was further modified with 3D-Printed parts to allow the frame to be compatible with the autonomy hardware.

#Assembly Resources
If this is your first time building a drone from scratch, please follow these links for more information. 


# Autopilot Firmware

The Pixracer R15 is compatible with both the Ardupilot and Px4 autopilot systems. These two firmware solutions are the industry standard for open development on aerial platforms. This firmware allows developers to send commands over the Mavlink communication protocol from an offboard computer to monitor system status, send control commands, or execute waypoint following among many other features. The choice between the two autopilots is a contentious one, but due to some previously experienced problems with Ardupilot, PX4 was chosen. 

## PX4
[PX4 Docs](https://docs.px4.io/master/en/development/development.html)

## Example Wiring
![grau_setup_pixracer_bottom 18025449](https://user-images.githubusercontent.com/71530565/166504159-0b59cb2a-f19e-4e6a-8b15-b7be67f20ca7.jpg)
![grau_setup_pixracer_top 140c229c](https://user-images.githubusercontent.com/71530565/166504166-0f48a0f2-6722-4584-8164-c2983981ee6d.jpg)







While this diagram does not show the exact components, it gives a good idea of how the whole drone system will be connected. The main difference between this diagram and the drone built for this tutorial is the use of a different PDB that does not supply direct power to the flight controller. Instead, the power module that is included with the Pixracer r15 is used for power. 


Installation instructions and setup [here](https://docs.px4.io/master/en/dev_setup/config_initial.html)




## Ardupilot
[Ardupilot Docs](https://ardupilot.org/)

