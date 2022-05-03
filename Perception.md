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

