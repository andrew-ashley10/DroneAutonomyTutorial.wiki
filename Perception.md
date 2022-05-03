# Person-Tracking Through Error Calculations on Human Keypoints
Python script for using a drone to track and follow a person. The drone sends video to your computer, which detects key points of your body. It then sends motion commands, determined through basic PID control, back to the drone in order to keep you well in the frame.

Currently, it is setup to work with the [Tello](https://store.dji.com/product/tello?vid=38421) drone, but it would be pretty easy to setup for any other drone. To do so, all you need to do is change where the video input source is coming from, and change the motion commands to match the drone you are working with. Alternatively, a good exercise would be to set this up as a ROS node that subscribes to an image topic and publishes velocity commands. 

## How it works:
There are two main processes happening: receiving and processing video input, and sending commands back to the drone. The input is processed to predict the key points of your body using [Posenet](https://blog.tensorflow.org/2018/05/real-time-human-pose-estimation-in.html). These keypoints are then used to calculate the error passed into the PID controllers. If you're not familiar with PID, a great introductory video can be found [here](https://www.youtube.com/watch?v=UR0hOmjaHp0).

The location of your nose is used to calculate the error for yaw and vertical movement. In other words, the drone will rotate left/right and move up and down to keep your nose close to the center of the image. The distance between your shoulders and hips are used to calculate the error for forwards/backwards movement. There is an expected shoulder-hip distance that corresponds to the optimal placement of the person in the frame. If the current shoulder-hip distance is too small, the drone will move closer to you to increase that distance (and vice versa).

Commands are then sent back to the drone based on the PID outputs. There is a toggle switch setup so that you can switch between manual control (via keyboard) and autonomy.



**The code currently works decently (as shown below) but the PID definitely can still be refined. I am also working on adding more tracking behaviors (for example, detecting when you turn and in what direction so that the drone can match left/right/movement better).**

## Video Example
https://drive.google.com/open?id=1hOpBfh_ndfvcmPzP6HPN33_v3nrxgVW9
![Image](https://drive.google.com/uc?export=view&id=1JmJF5Z2ZtPx9VWAVNK3aq-sYqAxyrvst)

## Requirements/Setup
### [TelloPy](https://github.com/hanyazou/TelloPy):
Allows you to easily send commands and receive video from the drone. Can be easily installed running `pip install tellopy`.

### [OpenCV-Python](https://pypi.org/project/opencv-python/):
`pip install opencv-contrib-python` If you receive an error related to Qt binaries that prevents the script from running, try installing the headless version instead with `pip install opencv-contrib-python-headless`. If you are still getting errors, also try the main version instead of contrib.

### [Simple-PID](https://github.com/m-lundberg/simple-pid):
Basic PID controller - `pip install simple-pid`.

### [Tensorflow](https://www.tensorflow.org/install/pip):
This code works with Tensorflow 1.15. It might work with Tensorflow 2 but you would need to make some modifications both in my script and the posenet python code. If you do use Tensorflow 1.15, keep in mind it is only compatible with Python 3.7 and older (including Python 2 I think).

### [Posenet-Python](https://github.com/rwightman/posenet-python):
For pose detection, I use this python port (made by [rwightman](https://github.com/rwightman) of the Tensorflow.js Posenet models created by Google. The models and code are already included here so it should work as long as you have Tensorflow set up properly.

### Other:
There are a few other packages you might need to install if you don't have them already, such as keyboard, pygame, and av.

## Usage
To start the script, run `track_person.py` with admin privileges (sudo). The automatic control is on from the start, but you can toggle it as well as control the drone manually using the keyboard controls below:
* **T** - toggle automatic control
* **Space** - take off (it won't take off automatically)
* **L** - land
* **Q** - rotate counter clockwise
* **E** - rotate clockwise
* **D** - move right
* **A** - move left
* **W** - move forward
* **S** - move backward
* **R** - reset commands (hover/attempt to stay still)


# Octomap Occupancy Grid Generation
## How it works:
For the planning stack, we need to take in information from the world from a sensor such as a camera. A stereo camera like the RealSense D435 uses [disparity matching](https://johnwlambert.github.io/stereo/) to determine how far away each pixel in an image is. Knowing this information, it creates a realistic-looking pointcloud of the environment directly in front of it like shown below.

![Screenshot from 2022-05-03 17-03-55](https://user-images.githubusercontent.com/36255112/166565995-1a4b980d-134b-4268-a28f-d852d45dfc30.png)

However, as you can see above, this modality has a couple problems:
* The points are noisy - this is worsened when you think about the fact that this is constantly running in real time.
* The resolution is high - planning at too high of a resolution is unnecessary, as the drone is only so small, and also takes up too much time.

That's where octomap comes in. An in-depth explanation can be found [here](https://ros-developer.com/2017/11/27/octomap-explanierend/), but in essence it solves both of our problems. It reduces the resolution into a cleaner "voxel grid", where each voxel is a cube of specified size. All points within a given voxel are mapped into that voxel. Octomap deals with noise by using a probabalistic approach that accumulates points over time. In other words, a single point won't ca
use its voxel to become occupied but rather multiple hits are required. The result of this is shown below, where this:

![Screenshot from 2022-05-03 17-19-17](https://user-images.githubusercontent.com/36255112/166568446-14a71a11-c0d5-4645-a0f4-0889b5623791.png)

becomes this:

![Screenshot from 2022-05-03 17-17-12](https://user-images.githubusercontent.com/36255112/166568332-8207d97b-cf4c-468f-b6a6-9c422f0d3e48.png)

## Requirements/Setup
### Octomap
One-liner to install all the Octomap stuff: `sudo apt-get install ros-<version>-octomap ros-<version>-octomap-server ros-<version>-octomap-mapping ros-<version>-octomap-ros ros-<version>-octomap-msgs` where version is replaced with your ROS version (e.g. noetic). 

Links can also be found below:
* [Octomap](https://wiki.ros.org/octomap)
* [Octomap_server](https://wiki.ros.org/octomap_server)
* [Octomap_mapping](https://wiki.ros.org/octomap_mapping)

### Realsense
This is only required if using Realsense pointcloud. Any other sensor will work as long as it can publish a `PointCloud2` topic. If you choose to use another sensor, make sure to modify the launch file provided here.

The easiest way to setup the realsense with ROS is through [these instructions](https://github.com/IntelRealSense/realsense-ros) following method 1 or 2. If you have done this, and it still isn't working, you might also have to follow [these instructions](https://github.com/IntelRealSense/librealsense/blob/development/doc/distribution_linux.md).

If using a Raspberry Pi, you will have to build the realsense packages from source.
Here are some helpful links for that:
* https://dev.intelrealsense.com/docs/compiling-librealsense-for-linux-ubuntu-guide
* https://github.com/IntelRealSense/librealsense/blob/master/doc/installation_raspbian.md
* https://ramith.fyi/setting-up-raspberry-pi-4-with-ubuntu-20-04-ros-intel-realsense/

## Usage
Note: Don't forget to source your ROS installation if you haven't already!

Open one terminal window and run `roslaunch realsense2_camera rs_camera.launch filters:=pointcloud` . This will bring up the realsense in ROS. After running this, you should be able to open Rviz and see the pointcloud if you switch to `camera_link` frame and add the `/camera/depth/color/points` topic. It should look similar to the pointcloud picture from earlier.

Now open another terminal and `roslaunch realsense_octomap.launch` to launch an octomap that subscribes to the realsense pointcloud. You should then be able to visualize a bunch of topic calculated by Octomap (the one from the picture above is from `/occupied_cells_vis_array`).

You can try to improve the performance by adding parameters from [here](http://wiki.ros.org/octomap_server) to the launch file and messing around with them.

Note: When running on a Pi, I ran into a problem where color wouldn't work. I circumvented this by opening an rqt gui via `rosrun rqt_configure rqt_configure` and messing around with the "stream" parameter until it worked.
