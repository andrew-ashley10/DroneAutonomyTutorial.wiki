# Communication with Drone
The planning, vehicle communication, and vehicle command of this example are handled in a single ROS node.

## ROS

## Mavros

## Full List of Requirements for Node 
### ROS Melodic/Noetic

Follow the instructions [here](http://wiki.ros.org/ROS/Installation)

### OMPL

Download [here](https://ompl.kavrakilab.org/).

### rospy

Some methods for installing ROS also install this package. If not, use the command `sudo apt-get install python3-rospy`

### PCL

`sudo apt install libpcl-dev`

### tflib

`pip install tflib`

# Planning

## Sample vs. Search Based Planning

## How this Example Works
The example that has been used in this repository uses a RRT* sample-based planner. The node subscribes to a topic that the perception publishes an octomap to. This subscriber constantly updates the node's "current" world map that the RRT* planner uses as an input. A path can be computed once if the environment is static, or can be written to update and "re-plan" the path at a standard rate so that it can respond to the vehicle's movement or movement in the environment. 

## OMPL

OMPL is a library that includes many different established planning algorithms and the framework to set them up and use these algorithms in your own autonomy code. <br>

[OMPL Overview Resource from CMU](https://bitbucket.org/castacks/core_planning_tutorial/raw/c8da578242cf8313aafbb986e5f265a9823ad6c1/doc/planning_presentation.pdf) (OMPL Specific slides start at 72)

[OMPL Getting Started Guide from its Developers](https://ompl.kavrakilab.org/OMPL_Primer.pdf)

# Video and Image Examples

Video example of planning system moving to a desired waypoint around a pillar. The column did not render in the gazebo simulation, so it is not visible.<br>
https://user-images.githubusercontent.com/71530565/166814087-86fc0ebb-371c-4a7e-9270-6c8fb3a12c09.mp4<br>
<br>


## Image of Simulation Test Environment <br>
![Screenshot from 2022-05-04 15-47-57](https://user-images.githubusercontent.com/71530565/166814515-ffd97835-07ca-4823-9ccd-46a06cdd7102.png)

## Example of path planned over a forward obstacle:
![Example of path planned over a forward obstacle: ](https://user-images.githubusercontent.com/71530565/166816123-9c5aaa7b-0030-4e4b-9b3f-1ef1458325e4.png)



# Quick Example of ROS Velocity Control

This example code shows a basic ROS node that can be used for subject tracking. The node subscribes to the `/bounding_boxes` topic where any person-detection solution can publish to. The only requirement is that the solution publish the distance of the subject from the center of frame to that topic.

Code here [link]
