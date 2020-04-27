Tutorial from 27.04.2020.

0. Summary:

  - ROS Concepts
  - Useful tools
  - Simulation of the Turtlebot3

1. [ROS Introduction](http://wiki.ros.org/ROS/Introduction)
  * Requirements
    - Ubuntu Linux (18.04 LTS)
    - Basic programming skills
  * [Concepts](http://wiki.ros.org/ROS/Concepts)
  * [Robots](https://robots.ros.org/)

2. [ROS Installation](http://wiki.ros.org/ROS/Installation)

Go for the ```ros-melodic-desktop-full```!

3. [TurtleBot3 packages](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)

Extra step:
```
sudo apt-get install ros-melodic-turtlebot3 ros-melodic-turtlebot3-simulations
```
Provided with the installation of ```ros-melodic-turtlebot3```.

- Hardware
- Control
- Simulation

4. Simulating the Turtle with Gazebo

```
export TURTLEBOT3_MODEL=burger
roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
```

5. Observing messages with ```rostopic```

Running
```
rostopic list
```
gives:

```
/clock
/cmd_vel
/gazebo/link_states
/gazebo/model_states
/gazebo/parameter_descriptions
/gazebo/parameter_updates
/gazebo/set_link_state
/gazebo/set_model_state
/imu
/joint_states
/odom
/rosout
/rosout_agg
/scan
/tf
```

Getting information from topics:
```
rostopic info /topic_name
```

What is important:
- ```/cmd_vel```
Type: [geometry_msgs/Twist](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/Twist.html). Controls the vehicle speed.

- ```/joint_states```
Type: [sensor_msgs/JointState](http://docs.ros.org/api/sensor_msgs/html/msg/JointState.html).
Shows the wheels speeds.

- ```/odom```
Type: [nav_msgs/Odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html).
Shows the vehicle speeds.

- ```/scan```
Type: [sensor_msgs/LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html)
Range sensor readings.

- ```/imu```
Type: [sensor_msgs/Imu](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Imu.html)
Inertial sensor readings.

6. Controlling the Turtle3
```
roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
```
Use 
```
rostopic echo /cmd_vel
```
to check what is being published to control the robot.

7. Running nodes

The ```rosnode``` command is used to get info from running nodes. Try:
```
rosnode list
```
To find information about a specific node:
```
rosnode info /node_name
```

Example:

```
rosnode info /rosout
```

The ```rosrun``` command allows you to execute specific modules from a package, like:
```
rosrun package_name exec_name
```
Try this out to check how nodes are connected to each other:

```
rosrun rqt_graph rqt_graph
```

In yet another terminal:
```
rosnode list
```

8. Controlling via rqt_gui
```
rosrun rqt_gui rqt_gui
```

Add Robot Steering plugin with ```/cmd_vel``` as topic. Check if the simulated robot moves.

9. List of important tools

- Commands:
  - ```rostopic```
  - ```rosnode```
  - ```roslaunch```
  - ```rosrun```

- Visualization and control:
 - ```rqt_graph```
 - ```rqt_gui```
 - ```rviz```

- Gazebo simulator
 - ```gazebo_ros```

10. References
 - [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials)
 - [TurtleBot3 eManual](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)

11. What is missing:
 - [Package creation](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)
 - [```rosserial```](http://wiki.ros.org/rosserial)
