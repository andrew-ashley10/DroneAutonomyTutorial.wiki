# Download PX4-Autopilot
If you have not downloaded the PX4 Autopilot software during the setup of the Pixracer r15 described in the hardware section, clone [this repository](https://github.com/PX4/PX4-Autopilot).

#Download Gazebo Simulator
If running the command `gazebo` in a new terminal does not open a blank simulation window, you must install gazebo.
Follow the instructions [here](https://dev.px4.io/v1.10_noredirect/en/setup/dev_env_linux_ubuntu.html#sim_nuttx)

# Running Autopilot
`cd PX4-Autopilot`
`make px4_sitl gazebo`
<img width="1392" alt="gazebo" src="https://user-images.githubusercontent.com/71530565/166745791-767571f7-a277-425b-9519-8c4d9548cab7.png">

# Connecting Simulation to Your Code with Mavros (installation described in Planning section)
run `    roslaunch mavros px4.launch fcu_url:="udp://:14540@localhost:14580"` to launch a mavros node that connects to the simulator. 

If you do not see something similar to the following when you type `rostopic list`, mavros has not connected to the simulator. Check what UDP port that the simulator is using and change the UDP url in the above command.

![Screenshot from 2022-05-04 15-26-06](https://user-images.githubusercontent.com/71530565/166811156-8b0e2d94-917b-4d68-b1de-6c3197f46a0b.png)

