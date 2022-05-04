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

### ros std_msgs
### PCL
### tflib

# Planning

## Sample vs. Graph Based Planning

## OMPL

OMPL is a library that includes many different established planning algorithms and the framework to set them up and use these algorithms in your own autonomy code. <br>

[OMPL Overview Resource from CMU](https://bitbucket.org/castacks/core_planning_tutorial/raw/c8da578242cf8313aafbb986e5f265a9823ad6c1/doc/planning_presentation.pdf) (OMPL Specific slides start at 72)

[OMPL Getting Started Guide from its Developers](https://ompl.kavrakilab.org/OMPL_Primer.pdf)

# Examples

Video example of planning system moving to a desired waypoint around a pillar. The column did not render in the gazebo simulation, so it is not visible.<br>
https://user-images.githubusercontent.com/71530565/166814087-86fc0ebb-371c-4a7e-9270-6c8fb3a12c09.mp4<br>
<br>


## Image of Simulation Test Environment <br>
![Screenshot from 2022-05-04 15-47-57](https://user-images.githubusercontent.com/71530565/166814515-ffd97835-07ca-4823-9ccd-46a06cdd7102.png)

## Example of path planned over a forward obstacle:
![Example of path planned over a forward obstacle: ](https://user-images.githubusercontent.com/71530565/166816123-9c5aaa7b-0030-4e4b-9b3f-1ef1458325e4.png)



# Quick Example of ROS Velocity Control

This example code shows a basic ROS node that can be used for subject tracking. The node subscribes to the `/bounding_boxes` topic where any person-detection solution can publish to. The only requirement is that the solution publish the distance of the subject from the center of frame to that topic.

`
#include <ros/ros.h>
#include <Eigen/Dense>
#include <vector>
#include <mavros_msgs/ParamSet.h>
#include <iostream>
#include <fstream>
#include <geometry_msgs/PoseStamped.h>
#include <geometry_msgs/TwistStamped.h>
#include <mavros_msgs/CommandBool.h>
#include <mavros_msgs/CommandTOL.h>
#include <mavros_msgs/SetMode.h>
#include <mavros_msgs/CommandCode.h>
#include <mavros_msgs/State.h>
#include <mavros_msgs/Waypoint.h>
#include <mavros_msgs/WaypointPush.h>
#include <mavros_msgs/WaypointReached.h>
#include <mavros_msgs/WaypointClear.h>
#include <sensor_msgs/Imu.h>
#include <std_msgs/Float32MultiArray.h>
#include <list>
#include <chrono>
#include <Eigen/Dense>
#include <cmath>
#include <fstream>
#include <time.h>
#include "pid.h"
#include <GeographicLib/LambertConformalConic.hpp> 



// #include <core_planning_tutorial/planning_tutorial.h>
// #include <octomap/octomap.h>


using namespace Eigen; 
using namespace GeographicLib; 
using namespace std;



mavros_msgs::State current_state;
ros::Publisher velocity_command_pub; 
ros::Subscriber state_sub; 
ros::Subscriber boxes_sub; 
ros::Subscriber laser_sub; 


double kPx,kIx,kDx, minx, maxx, dtx, valx= 0; 
double kPy,kIy,kDy, miny, maxy, dty, valy= 0; 

//should initially set as null? 
double xError,yError,zError = 0; 
double oldXError, oldYError, oldZError = 0; 



ros::Time lastTime; 


//dt, max, min, kp, kd, ki
//fix update rate
PID pidX = PID(0.1, 1, -1, 0.001, 0.0001, 0.0);
PID pidY = PID(0.1, 1, -1, 0.001, 0.0001, 0.0);
PID pidZ = PID(0.1, 1, -1, 0.001, 0.0001, 0.0);


void laser_cb(const std_msgs::Float32MultiArray::ConstPtr& msg)
{

    std::cout<<"in lasercb"<<std::endl; 

}
void boxes_cb(const std_msgs::Float32MultiArray::ConstPtr& msg)
{

    std::cout<<"in boxescb"<<std::endl; 

    //for pid update checking later
    oldXError = xError; 
    oldYError = yError; 
    oldZError = zError; 

    //set new errors
    xError = msg->data[0]; 
    yError = msg->data[1];
    zError = msg->data[2]; 

    //receiveTime = ros::Time::now(); 

    std::cout<<"    X: "<<xError<<"    Y: "<<yError<<std::endl; 

}


void state_cb(const mavros_msgs::State::ConstPtr& msg){
    current_state = *msg;
}

void sendVelocityCommand(double x, double y, double z)
{

    //create message
    geometry_msgs::TwistStamped vel_cmd;

    vel_cmd.twist.linear.x = 0;
    vel_cmd.twist.linear.y = 1;
    vel_cmd.twist.linear.z = 0; 

    //timestamp
    vel_cmd.header.stamp = ros::Time::now();

    velocity_command_pub.publish(vel_cmd);

    // ros::spinOnce(); 
}







int main(int argc, char **argv)
{




    //initialize logfile
    std::ofstream logFile("logfile.csv");



    ros::init(argc, argv, "offb_node");
    ros::NodeHandle nh;

    ros::Subscriber state_sub = nh.subscribe<mavros_msgs::State>
            ("mavros/state", 10, state_cb);
    ros::Publisher local_pos_pub = nh.advertise<geometry_msgs::PoseStamped>
            ("mavros/setpoint_position/local", 10);
    velocity_command_pub = nh.advertise<geometry_msgs::TwistStamped>
            ("/mavros/setpoint_velocity/cmd_vel", 100); 
    ros::ServiceClient arming_client = nh.serviceClient<mavros_msgs::CommandBool>
            ("mavros/cmd/arming");
    ros::ServiceClient set_mode_client = nh.serviceClient<mavros_msgs::SetMode>
            ("mavros/set_mode");

    boxes_sub = nh.subscribe<std_msgs::Float32MultiArray>("bounding_boxes", 1000, boxes_cb);
    laser_sub = nh.subscribe<std_msgs::Float32MultiArray>("laserSensors", 1000, laser_cb);



    //the setpoint publishing rate MUST be faster than 2Hz
    ros::Rate rate(20.0);

    // wait for FCU connection
    while(ros::ok() && !current_state.connected){
        ros::spinOnce();
        rate.sleep();
    }

    geometry_msgs::PoseStamped pose;
    pose.pose.position.x = 0;
    pose.pose.position.y = 0;
    pose.pose.position.z = 2;

    //send a few setpoints before starting
    for(int i = 100; ros::ok() && i > 0; --i){
        local_pos_pub.publish(pose);
        ros::spinOnce();
        rate.sleep();
    }

    mavros_msgs::SetMode offb_set_mode;
    offb_set_mode.request.custom_mode = "OFFBOARD";

    mavros_msgs::CommandBool arm_cmd;
    arm_cmd.request.value = true;

    ros::Time last_request = ros::Time::now();

    while(true){
        if( current_state.mode != "OFFBOARD" &&
            (ros::Time::now() - last_request > ros::Duration(5.0))){
            if( set_mode_client.call(offb_set_mode) &&
                offb_set_mode.response.mode_sent){
                ROS_INFO("Offboard enabled");
            }
            last_request = ros::Time::now();
        } else {
            if( !current_state.armed &&
                (ros::Time::now() - last_request > ros::Duration(5.0))){
                if( arming_client.call(arm_cmd) &&
                    arm_cmd.response.success){
                    ROS_INFO("Vehicle armed");
                }
                last_request = ros::Time::now();
            }

            cout<<"in else"<<endl;
            
        }


        ////////////////////////////////////////////////////////////
        //main part
        ////////////////////////////////////////////////////////////

        // cout<<"looping"<<endl;
        //velocity output calculations
        if(xError == oldXError && yError == oldYError && zError == oldZError)
        {
            //point to be wary of, should I update pids even if zero? 
            //sendVelocityCommand(0,0,0); 

            cout<<"error match old error"<<endl; 
        }


        else{

            //point to be wary of,  
            double elapsedTime = ros::Time::now().toSec() - lastTime.toSec();



            //can just add here for error graph
            //logfile<<xError<<yError<<zError<<endl; 


            // //update pids
            // double xOut = pidX.calculate(0, xError, elapsedTime);
            // double yOut = pidY.calculate(0, yError, elapsedTime);
            // double zOut = pidZ.calculate(0, zError, elapsedTime);

            //update pids testing with constant time sending
            double xOut = pidX.calculate(0, xError);
            double yOut = pidY.calculate(0, yError);
            double zOut = pidZ.calculate(0, zError);
    

            cout<<"XError: "<<xError<<"YError: "<< yError<<endl;
            //send velocity command
            cout<<"XVel: "<<xOut<<"     YVel: "<<yOut<<"     ZVel: "<<zOut<<endl; 

            logFile<<xOut<<yOut<<zOut<<endl; 



            //still add checks for lasers
            sendVelocityCommand(xOut, yOut, zOut); 


            lastTime = ros::Time::now(); 

        }
       



        // local_pos_pub.publish(pose);

        ros::spinOnce();
        rate.sleep();
    }

    return 0;




//     baseRobot.modeSetting(); 

//     ROS_INFO("Attempted to switch modes");



//     // baseRobot.arm(); 


// // // WAIT FOR RPIC TO COMMAND MISSION START ON COMMAND LINE
// //     do 
// //     {
// //     cout << '\n' << "Press a key to takeoff...";
// //     } while (cin.get() != '\n');


// //     std::cout<<"taking off...";
// //     //for this experiment: takeoff and THEN start mission
// //     baseRobot.takeoff();
// //     // usleep(10000000);

// // //TODO: setup some type of loop to keep watching the person.. maybe add failsafe if feeling adventurous 

// // WAIT FOR RPIC TO COMMAND MISSION START ON COMMAND LINE
//     do 
//     {
//     cout << '\n' << "Press a key to start following...";
//     } while (cin.get() != '\n');



// //starts loop for offboard control to follow person
// // baseRobot.followPerson();
// bool a = true; 
// int n = 0; 
// while(a){

//     ROS_INFO("Sending nextset of commands");


//     baseRobot.sendVelocityCommand(10, 0,0);

//     usleep(4000000);

//     baseRobot.sendVelocityCommand(-10,0,0); 


//     if(n==10){
//         a = false; 
//     }
//     n++;
// }

// //demo finished
//   ROS_INFO("Completed misison...");


//     ros::spin(); 


}`
