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

2. [Installation](http://wiki.ros.org/ROS/Installation)

Go for the ```ros-melodic-desktop-full```!

Extra step:
```
sudo apt-get install ros-melodic-turtlebot3 ros-melodic-turtlebot3-simulations
```
3. [Workspace Configuration](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

4. Tools

- Commands:
  - ```rosnode```
  - ```rostopic```
  - ```roscd```

- Framework and package build tools:
  - ```rosdep```
  - ```catkin_make```
  - ```catkin_create_pkg```

- Visualization:
 - ```rqt_graph```
 - ```rviz```

- Gazebo simulator
 - ```gazebo_ros```

5. [TurtleBot3 packages](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)

Provided with the installation of ```ros-melodic-turtlebot3```.

- Hardware
- Control
- Simulation

6. Running nodes
- Using rosrun:

```
roscore
```
And in another terminal:
```
rosrun package_name exec_name
```
In yet another terminal:
```
rosnode list
```

To get info from nodes:
```
rosnode info /node_name
```

Example:

```
rosnode info /rosout
```

- Using roslaunch:

```
roslaunch package_name launchfile
```

7. Simulating the Turtle with Gazebo
```
export TURTLEBOT3_MODEL=burger
roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
```

8. Observing messages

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
Try this out:

```
rosrun rqt_graph rqt_graph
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

9. Controlling the Turtle3
```
roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
```
Use 
```
rostopic echo /cmd_vel
```
to check what is being published to control the robot.

10. Controlling via rqt_gui
```
rosrun rqt_gui rqt_gui
```
Add Robot Steering plugin with ```/cmd_vel``` as topic. Check if the simulated robot moves.

11. References
 - [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials)
 - [TurtleBot3 eManual](http://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)

12. What is missing:
 - [Package creation](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)
 - [```rosserial```](http://wiki.ros.org/rosserial)
