0. Summary
* Package creation
* Topic publisher
* Launchfile

1. Package creation

Creating a package:
```
catkin_create_pkg package_name dependency_1 ... dependency_n
```

From the ```workspace/src``` folder:
```
catkin_create_pkg turtle_controller rospy geometry_msgs
```

2. Topic publisher
Code snippet

3. Launchfile
Code snippet

Setting up parameters

4. Running the simulation
Using our created roslaunch file.
```
roslaunch turtle_controller simulation.launch
```
5. Subscribing to topics
Code snippet

7. Using the simulated lidar as obstacle detector
Code snippet