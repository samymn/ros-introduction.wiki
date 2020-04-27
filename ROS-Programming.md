# Summary
- Workspace configuration
- Package creation
- Topic Publisher
- Launchfiles
- Topic Subscriber

# [Workspace Configuration](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

# Package creation
1. Source your workspace, if not done automatically.
2. From the ```workspace/src``` folder:
```
catkin_create_pkg pkg_name dependency_1 ... dependency_n
```

For our example:
```
catkin_create_pkg turtle_controller rospy geometry_msgs sensor_msgs
```

Move to the ```workspace``` folder and run:
```
catkin_make turtle_controller
```

Check your ```package.xml``` manifest file.

# Topic publisher
Let's create our first node in Python.

1. Create a file with the following content and save it to ```workspace/turtle_controller/src/velocity_publisher.py```:

```python
#!/usr/bin/env python
# Publishes a Twist message

import rospy
from geometry_msgs.msg import Twist

class TwistPublisher:

    # Constructor
    def __init__(self, topic):
    
        self.publisher = rospy.Publisher(topic, Twist, queue_size=10)
        rospy.init_node('velocity_publisher', anonymous=True)
    
    # Create and publishes message    
    def msg_publish(self, linear, angular):
    
        vel_msg = Twist()
        vel_msg.linear.x = linear
        vel_msg.angular.z = angular
        
        self.publisher.publish(vel_msg)
        
if __name__ == '__main__':

    twist_pub = TwistPublisher('/cmd_vel')
    rate = rospy.Rate(10)

    try:
        while not rospy.is_shutdown():
            twist_pub.msg_publish(0, 0.2)
            rate.sleep()
    except rospy.ROSInterruptException:
        pass
```

2. Make it executable running:
```
chmod +x velocity_publisher.py
```

3. Run it!
```
export TURTLEBOT3_MODEL=burger
```
```
roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
```
From another terminal:
```
rosrun turtle_controller velocity_publisher.py
```

Running 
```
rosnode list
```
 and
```
rostopic list
```
must show our running node and its topic.

# Launchfiles
It is a more complete way of running nodes!

1. Create a folder named ```launch``` inside your package folder.
2. Create a file named ```turtle_controller.launch``` inside the ```launch``` folder with the following content:
```xml
<launch>

  <!-- To launch the gazebo simulator -->
  <include file="$(find turtlebot3_gazebo)/launch/turtlebot3_empty_world.launch" />

  <!-- Our node is here -->
  <node pkg="turtle_controller" name="velocity_publisher" type="velocity_publisher.py" />

</launch>
```
NOTE: Using
```
  <!-- Sets the model environment variable -->
  <env name="TURTLEBOT3_MODEL" value="burger" />
```
in the launchfile will not work. As stated [here](http://wiki.ros.org/roslaunch/XML/env), the ```<env>``` tag will not be recognized when passed to the included launchfile (it uses $(env TURTLEBOT_MODEL)).

To have this permanently set, add the export to your ```.bashrc``` file:
```
export TURTLEBOT3_MODEL=burger
```

3. Try out the launchfile:
```
roslaunch turtle_controller turtle_controller.launch
```

# Adding a subscriber to our package
Here we are going to create a simple message reader for the simulated laser scanner.

1. Add a file named ```obstacle_detector.py``` with the following content to the ```turtle_controller/src``` folder:
```python
#!/usr/bin/env python
# Subcribes to a LaserScan message

import rospy
from sensor_msgs.msg import LaserScan

class ObstacleDetector:

    # Constructor
    def __init__(self, topic):
        self.subscriber = rospy.Subscriber(topic, LaserScan, self.callback)
        rospy.init_node('obstacle_detector', anonymous=True)
        
    def callback(self, data):
                ranges = data.ranges
                print "Minimal range: ", min(ranges)
    
        
if __name__ == '__main__':

    twist_pub = ObstacleDetector('/scan')

    try:
        while not rospy.is_shutdown():
            rospy.spin()
    except rospy.ROSInterruptException:
        pass

``` 

2. Make it executable:
```
chmod +x obstacle_detector.py
```

3. Create yet another launchfile named ```obstacle_detector.launch``` reusing the previous one:
```xml
<launch>

  <!-- To launch the gazebo simulator -->
  <include file="$(find turtle_controller)/launch/turtle_controller.launch" />

  <!-- Our new node is here -->
  <node pkg="turtle_controller" name="obstacle_detector" type="obstacle_detector.py" />

</launch>
```
4. Run it!
```
roslaunch turtle_controller obstacle_detector.launch
```
5. Have fun!

# Framework and package build tools:
  - ```rosdep```
  - ```catkin_make```
  - ```catkin_create_pkg```

