# Test 03

# Part 1

**5 questions × 2 marks \= 10 marks**

### Q1. Starting your first simulation

You have just opened your Ubuntu computer and want to control a turtle using your keyboard.

1. Write the command to start the Turtlesim node.  
	- ros2 run turtlesim turtlesim_node
2. Write the command to start the keyboard control node.  
	- ros2 run turtlesim turtle_teleop_key
3. Which terminal must be active to control the turtle?  
	- the one that is running turtle_teleop_key
4. What happens if you close the keyboard control terminal while Turtlesim is still running?
	- it will just stop moving the turtle, but the node will still alive and running

### Q2. Exploring ROS 2 nodes

Assume that Turtlesim and the keyboard controller are running.

1. Write the command to display all active ROS 2 nodes.  
	- ros2 node list
2. Write the command to display detailed information about the Turtlesim node.  
	- ros2 node info /turtlesim_node 
3. Identify one publisher and one subscriber belonging to the Turtlesim node.  
	- pub: /turtle1/pose
	- sub: /turtle1/cmd_vel
4. Can a single ROS 2 node be a publisher, subscriber, service server and action server simultaneously?
	- yes for sure

### Q3. Understanding ROS 2 topics

Write the appropriate command to perform each task.

| Task                                           | Command                          |
| :--------------------------------------------- | :------------------------------- |
| Display all available topics                   | ros2 topic list                  |
| Display all topics with their message types    | ros2 topic list -t               |
| Display information about `/turtle1/cmd_vel`   | ros2 topic info /turtle1/cmd_vel |
| Print messages published on `/turtle1/cmd_vel` | ros2 topic echo /turtle1/cmd_vel |
| Measure the frequency of `/turtle1/pose`       | ros2 topic hz /turtle1/cmd_vel   |

### Q4. Understanding ROS 2 interfaces

A robot receives the following message on its velocity topic.

```
linear:
  x: 2.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 1.0
```

Answer the following questions.

1. What is the complete ROS 2 message type?  
	- twist
2. Write the command to display its interface definition.  
	- ros2 interface show geometry_msgs/msg/Twist
3. What does `linear.x` represent?  
	- linear velocity component along its local x-axis *
4. What does `angular.z` represent?  
	- angular velocity component around its local z-axis *
5. Describe the expected movement of the turtle if this message is continuously published.
	- the turtle will drive in a counter-clockwise circle

	**note* : I will explain deep a little bit. Twist actually called Spatial Velocity in geometric and spatial linear algebra. The spatial velocity is a 6 dimensional spatial vector, the first 3 axis represent the linear part and the last 3 the angular part. we use it in ros2 because it is standard message, but most developer don't know that there is a reason for that. in spatial dynamics, and specifically in Screw Axis theory, we use something called screw axis to represent the joint ability move in Euclidian space. when we multiply this screw axis vector with the angular velocity of a joint, we get the twist (which is Spatial Velocity): $$
\begin{gathered}
\mathcal{V} = \mathcal{S}\dot{\theta} \\
\text{where } \mathcal{V} \text{ is Twist, } \mathcal{S} \text{ is Screw Axis, and } \dot{\theta} \text{ is the angular velocity of the joint.}
\end{gathered}
	$$if interested, you can take a look at my animated (with *manim lib*) course on the topic: 
	https://youtube.com/playlist?list=PLP3HibeooU00&si=XfH4wHbKwsevkjG3
	Unlisted, will be published after a few months.
### Q5. True or False

Correct the false statements.

| Statement                                                                              | True / False                                         |
| :------------------------------------------------------------------------------------- | :--------------------------------------------------- |
| A ROS 2 action can provide feedback before completing its goal.                        | True                                                 |
| `ros2 topic echo` publishes messages to a topic.                                       | False, it listen to a topic                          |
| A ROS 2 topic can have multiple publishers.                                            | True                                                 |
| `ros2 node list` displays all available topics.                                        | False, all available nodes                           |
| A ROS 2 service supports continuous intermediate feedback as part of a single request. | False, this is true for Action in ROS2               |
| Multicast sends data to a group of receivers.                                          | True. not sure                                       |
| Every ROS 2 node must run on the same computer.                                        | False, due to DDS, it can run on diifurent computers |
| `ros2 interface show` can display a service definition.                                | False, can display a message definition.             |

---

# Part 2

**5 questions × 4 marks \= 20 marks**

### Q6. Moving the turtle without a keyboard

Your keyboard controller is unavailable. You must control the turtle using terminal commands only.

Write the complete publishing command for each movement.

| Task                    | Linear X | Angular Z | Command                                                                                                                          |
| :---------------------- | -------: | --------: | -------------------------------------------------------------------------------------------------------------------------------- |
| Move forward            |      2.0 |       0.0 | ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"  |
| Move backward           |     −2.0 |       0.0 | ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: -2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" |
| Rotate counterclockwise |      0.0 |       1.5 | ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.5}}"  |
| Rotate clockwise        |      0.0 |      −1.5 | ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: -1.5}}" |
| Move in a circle        |      2.0 |       1.0 | ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}"  |
| Stop moving             |      0.0 |       0.0 | ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"  |
|                         |          |           |                                                                                                                                  |

Additionally, explain the difference between publishing using the following options.

- `--once`  
	- publish one time
- `--rate 5`  
	- publish 5 times every 1s
- `--rate 10`
	- publish 10 times every 1s

### Q7. Investigating live communication

Consider the following ROS 2 system.

```
┌──────────────────────┐
│   Keyboard Control   │
│    /teleop_turtle    │
└──────────┬───────────┘
           │
           ▼
   /turtle1/cmd_vel
           │
           ▼
┌──────────────────────┐
│      /turtlesim      │
└──────────┬───────────┘
           │
           ▼
     /turtle1/pose
```

Perform the following tasks.
firs i runned: 
ros2 run turtlesim turtlesim_node 
ros2 run turtlesim turtle_teleop_key

1. Print the velocity commands in a separate terminal. 
	- ros2 topic echo /turtle1/cmd_vel
2. Press the forward arrow key and record the message. 
	```
	saaid@autonomind:~/Test3$ ros2 topic echo /turtle1/cmd_vel
	linear:
	  x: 2.0
	  y: 0.0
	  z: 0.0
	angular:
	  x: 0.0
	  y: 0.0
	  z: 0.0
	---
	```
3. Press the left arrow key and record the message. 
	```
	linear:
	  x: 0.0
	  y: 0.0
	  z: 0.0
	angular:
	  x: 0.0
	  y: 0.0
	  z: 2.0
	---
	```
4. Print the turtle's current position in another terminal.  
	- ros2 topic echo /turtle1/pose
	```
	x: 7.560444355010986
	y: 5.544444561004639
	theta: 2.0160000324249268
	linear_velocity: 0.0
	angular_velocity: 0.0
	---
	```
5. Measure the publishing frequency of the pose topic.  
	- ros2 topic hz /turtle1/pose
	```
	saaid@autonomind:~/Test3$ ros2 topic hz /turtle1/posese
	average rate: 62.498
		min: 0.015s max: 0.017s std dev: 0.00047s window: 61
	average rate: 62.489
		min: 0.015s max: 0.017s std dev: 0.00048s window: 124
	average rate: 62.495
		min: 0.015s max: 0.017s std dev: 0.00048s window: 186
	```
6. Explain why the pose topic continues publishing while the turtle is stationary, but the keyboard velocity topic may remain silent.
	* because the node used Topics communication protocol for publishing the pose msg, and in this protocol the publisher will publish despite the fact that no one is listinning. and about the keyboard being silent, it has nothing to do with the publisher.

### Q8. Exploring and calling services

You want to create a second turtle.

Before calling any service, investigate the ROS 2 system using terminal commands.

1. Display all available services.  
	```
	saaid@autonomind:~/Test3$ ros2 service list
	/clear
	/kill
	/reset
	/spawn
	/teleop_turtle/describe_parameters
	/teleop_turtle/get_parameter_types
	/teleop_turtle/get_parameters
	/teleop_turtle/get_type_description
	/teleop_turtle/list_parameters
	/teleop_turtle/set_parameters
	/teleop_turtle/set_parameters_atomically
	/turtle1/set_pen
	/turtle1/teleport_absolute
	/turtle1/teleport_relative
	/turtlesim/describe_parameters
	/turtlesim/get_parameter_types
	/turtlesim/get_parameters
	/turtlesim/get_type_description
	/turtlesim/list_parameters
	/turtlesim/set_parameters
	/turtlesim/set_parameters_atomically
	```
2. Display all services with their interface types.  
	```
	saaid@autonomind:~/Test3$ ros2 service list -t
	/clear [std_srvs/srv/Empty]
	/kill [turtlesim_msgs/srv/Kill]
	/reset [std_srvs/srv/Empty]
	/spawn [turtlesim_msgs/srv/Spawn]
	/teleop_turtle/describe_parameters [rcl_interfaces/srv/DescribeParameters]
	/teleop_turtle/get_parameter_types [rcl_interfaces/srv/GetParameterTypes]
	/teleop_turtle/get_parameters [rcl_interfaces/srv/GetParameters]
	/teleop_turtle/get_type_description [type_description_interfaces/srv/GetTypeDescription]
	/teleop_turtle/list_parameters [rcl_interfaces/srv/ListParameters]
	/teleop_turtle/set_parameters [rcl_interfaces/srv/SetParameters]
	/teleop_turtle/set_parameters_atomically [rcl_interfaces/srv/SetParametersAtomically]
	/turtle1/set_pen [turtlesim_msgs/srv/SetPen]
	/turtle1/teleport_absolute [turtlesim_msgs/srv/TeleportAbsolute]
	/turtle1/teleport_relative [turtlesim_msgs/srv/TeleportRelative]
	/turtlesim/describe_parameters [rcl_interfaces/srv/DescribeParameters]
	/turtlesim/get_parameter_types [rcl_interfaces/srv/GetParameterTypes]
	/turtlesim/get_parameters [rcl_interfaces/srv/GetParameters]
	/turtlesim/get_type_description [type_description_interfaces/srv/GetTypeDescription]
	/turtlesim/list_parameters [rcl_interfaces/srv/ListParameters]
	/turtlesim/set_parameters [rcl_interfaces/srv/SetParameters]
	/turtlesim/set_parameters_atomically [rcl_interfaces/srv/SetParametersAtomically]
	
	```
3. Find the interface type of `/spawn`.  
	```
	saaid@autonomind:~/Test3$ ros2 service type /spawn
	turtlesim_msgs/srv/Spawn
	```
4. Display detailed information about `/spawn`.  
	```
	saaid@autonomind:~/Test3$ ros2 service info /spawn
	Type: turtlesim_msgs/srv/Spawn
	Clients count: 0
	Services count: 1
	```
5. Display its request and response structure.  
	```
	saaid@autonomind:~/Test3$ ros2 interface show turtlesim/srv/Spawn
	Could not find the resource 'turtlesim' of type 'rosidl_interfaces'
	saaid@autonomind:~/Test3$ ros2 interface show turtlesim_msgs/srv/Spawn
	float32 x
	float32 y
	float32 theta
	string name # Optional.  A unique name will be created and returned if this is empty
	---
	string name
	```
	this error happened because Im using the last ROS2 dist
6. Explain the meaning of the `---` separator in a service interface.
	- above it is the request def, and under it is the respose def

Finally, call the service to create a turtle with the following properties.

| Parameter | Value |
| :---- | :---- |
| Name | `robot2` |
| X | 3.0 |
| Y | 7.0 |
| Theta | 1.57 |
```
saaid@autonomind:~$ ros2 service call /spawn turtlesim_msgs/srv/Spawn "{x: 3.0, y: 7.0, theta: 1.57, name: 'robot2'}"
waiting for service to become available...
requester: making request: turtlesim_msgs.srv.Spawn_Request(x=3.0, y=7.0, theta=1.57, name='robot2')

response:
turtlesim_msgs.srv.Spawn_Response(name='robot2')
```

### Q9. Managing multiple turtles

You currently have two turtles.

```
  Y
 11 ┌───────────────────────────┐
    │                           │
  7 │       ▲ robot2            │
    │                           │
  5 │             ► turtle1     │
    │                           │
    │                           │
  0 └───────────────────────────┘ X
    0       3     5            11
```

Using terminal commands only:

1. Display the new topics created after spawning `robot2`.  
	```
	saaid@autonomind:~/Test3$ ros2 topic list
	/parameter_events
	/robot2/cmd_vel
	/robot2/color_sensor
	/robot2/pose
	/rosout
	/turtle1/cmd_vel
	/turtle1/color_sensor
	/turtle1/pose
	
	```
2. Move `robot2` forward without moving `turtle1`.  
	```
	saaid@autonomind:~/Test3$  ros2 topic pub /robot2/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}}"
	publisher: beginning loop
	publishing #1: geometry_msgs.msg.Twist(linear=geometry_msgs.msg.Vector3(x=2.0, y=0.0, z=0.0), angular=geometry_msgs.msg.Vector3(x=0.0, y=0.0, z=0.0))
	
	publishing #2: geometry_msgs.msg.Twist(linear=geometry_msgs.msg.Vector3(x=2.0, y=0.0, z=0.0), angular=geometry_msgs.msg.Vector3(x=0.0, y=0.0, z=0.0))
	
	```
3. Print the current position of `robot2`.  
	```
	---
	x: 3.0350615978240967
	y: 11.088889122009277
	theta: 1.5700000524520874
	linear_velocity: 0.0
	angular_velocity: 0.0
	
	```
4. Remove `turtle1` using a service.  
	```
	saaid@autonomind:~/Test3ros2 service call /kill turtlesim_msgs/srv/Kill "{name: 'turtle1'}"}"
	requester: making request: turtlesim_msgs.srv.Kill_Request(name='turtle1')
	
	response:
	turtlesim_msgs.srv.Kill_Response()
	
	```
5. Clear the background trails without removing `robot2`.  
	```
	saaid@autonomind:~/Test3$ ros2 service call /clear std_srvs/srv/Empty "{}"
	waiting for service to become available...
	requester: making request: std_srvs.srv.Empty_Request()
	
	response:
	std_srvs.srv.Empty_Response()
	```
6. Reset the entire simulation.
	```
	saaid@autonomind:~/Test3$ ros2 service call /reset std_srvs/srv/Empty "{}"
	waiting for service to become available...
	requester: making request: std_srvs.srv.Empty_Request()
	
	response:
	std_srvs.srv.Empty_Response()
	
	```

Explain the difference between the following services.

- `/kill`  
	- to delete one specific turtle
- `/clear`  
	- to delete all the lines
- `/reset`
	- everything will be deleted and re set to initial state

### Q10. Reading ROS 2 message interfaces

You are working with a robot equipped with a camera, LiDAR and IMU.

Complete the following table using ROS 2 interface commands.

| Interface                   | Purpose | Main fields |
| :-------------------------- | :------ | :---------- |
| `std_msgs/msg/String`       |take text string|string data|
| `std_msgs/msg/Float32`      |take 32-bit floating-point value|float32 data|
| `geometry_msgs/msg/Twist`   |spatial 6D vector for linear and angular velocity|linear and angular, each a Vector3 with x, y, z|
| `geometry_msgs/msg/Point`   |represent a point in 3D space|float64 x, float64 y, float64 z|
| `sensor_msgs/msg/LaserScan` |epresents a planar laser scan|header, angle_min, angle_max, angle_increment, time_increment, scan_time, range_min, range_max, ranges, intensities|
| `sensor_msgs/msg/Imu`       |used for orientation, angular velocity, and linear acceleration, which mean a 9D sensor|header, orientation, angular_velocity, linear_acceleration, plus a covariance array for each measurement|
| `sensor_msgs/msg/Image`     |take image inside it|header, height, width, encoding, is_bigendian, step, data|

Then answer the following questions.

1. Which command displays all available ROS 2 interfaces?
	- ros2 interface list
3. Which field contains distance measurements in `LaserScan`?
	- i think its ranges
4. Which field contains angular velocity in `Imu`?
	- angular_velocity and it has 3 field x,y and z
5. What is the difference between `float32` and `float32[]`?
	- float32 holds one 32-bit floating-point value and with [] it can hold a sequance or an single dimension array of them
6. Why does ROS 2 provide different message packages instead of using a single message type for everything?
	- for 100 reason, i will mention 2 of them, first because it way more easy for developer to use others packages, and second i can say to optimaize the memory, imagine what happened if we use one msg type and because it general so it should be something like float64 huge array, this a waste of memory for a lot of different application that need to send-recive small msgs, single letters or numbers, smal strings etc. 

---

# Part 3

**5 questions × 6 marks \= 30 marks**

### Q11. ROS 2 Actions

A turtle must rotate until it reaches a specific orientation. During the rotation, you want to monitor its progress and have the ability to cancel the operation.

```
┌────────────────┐                  ┌────────────────┐
│                │ ──── Goal ─────► │                │
│                │                  │                │
│ Action Client  │ ◄── Feedback ─── │ Action Server  │
│                │                  │                │
│                │ ◄─── Result ──── │                │
└────────────────┘                  └────────────────┘
```

1. Why is an action suitable for this task?  
	- because we want a continus feedback and the ability to cancel the operation anytime, and thats exactly what is action for in ros2
2. Write the command to list all available actions.  
	- ros2 action list
3. Display all actions with their interface types.  
	- ros2 action list -t
4. Display detailed information about `/turtle1/rotate_absolute`.  
	- ros2 action info /turtle1/rotate_absolute
5. Display its complete interface definition.  
	- ros2 interface show /turtle1/rotate_absolute
6. Identify the goal, result and feedback fields.  
	- goal: float32 theta
	- result: float32 delta
	- feedback: float32 remaining
7. Send a goal to rotate the turtle to an absolute orientation of 3.14 radians while displaying feedback.  
	- ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
8. Explain the difference between feedback and result.
	- the feedback is sending during the moving, when it is done, the result will be sent

### Q12. Topic, Service or Action?

You are designing a warehouse delivery robot.

Choose the most suitable ROS 2 communication mechanism for each situation and justify your choice.

| Situation                                                           | Topic / Service / Action | Reason                         |
| :------------------------------------------------------------------ | :----------------------- | :----------------------------- |
| Streaming camera images at 30 FPS                                   | Topic                    | Continues and asyncron         |
| Requesting the current battery percentage once                      | Service                  | Once and syncron               |
| Navigating to a destination 100 meters away with progress updates   | Action                   | Long mission and update needed |
| Continuously publishing IMU measurements                            | Topic                    | Continues and asyncron         |
| Resetting the robot's configuration                                 | Service                  | Once and syncron               |
| Moving a robotic arm while monitoring progress                      | Action                   | Long mission and update needed |
| Publishing velocity commands continuously                           | Topic                    | Continues and asyncron         |
| Creating a new turtle in Turtlesim                                  | Service                  | Once and syncron               |
| Rotating a turtle to a target orientation with cancellation support | Action                   | Long mission and update needed |
| Continuously monitoring the robot's position                        | Topic                    | Continues and asyncron         |

**Additional challenge**

Can you implement a long-running operation using a service? If yes, what limitations would you face compared with an action?
Yes we can but we will have the risk of 2 thing: we cannot stop it if something went wrong, and we will not be able to monitor its progress.
### Q13. DDS Discovery and Networking

Consider two computers connected to the same local network. Both are running ROS 2 with DDS-based middleware.

```
          Computer A                  Computer B
       192.168.1.10                 192.168.1.20

    ┌─────────────────┐          ┌─────────────────┐
    │ Camera Node     │          │ Processing Node │
    │                 │          │                 │
    │   Publisher     │          │   Subscriber    │
    └────────┬────────┘          └────────┬────────┘
             │                            │
             └──────────┐      ┌──────────┘
                        │      │
                   ┌────┴──────┴────┐
                   │ Network Switch │
                   └────────────────┘
```

Both nodes use the topic `/camera/image_raw` and a compatible message type.

Answer the following questions.

1. How can the two nodes discover each other without manually entering their IP addresses? 
	- in DDS multicast, each node interduce it self to other nodes. in that way all nodes in the network know each other
2. What is the role of multicast during DDS discovery? 
	- let the nodes know each other
3. What is the difference between unicast, multicast and broadcast?  
	- Unicast send a packet to one specefic device.
	- Multicast send a packet to devices that have joined a specific group.
	- Broadcast send a packet to every device in the local broadcast domain.
4. Does DDS always use multicast to transfer actual topic messages? Explain.  
	- No, we can set the DDS to multicast in specific actions and to unicast on others.
5. What could happen if the network blocks multicast traffic during default multicast-based discovery?  
	- the subscriber and publisher may not be able to communicate because they didnt know about each other
6. What happens if the two computers use different `ROS_DOMAIN_ID` values under normal DDS discovery?  
	- well, because they are in different ROS_DOMAIN_ID that mean they are in different DDS domin. So they are seprated completly, even if they are physically on the same device.
7. Can communication still be configured if multicast is unavailable? Explain conceptually.
	- I think we can for examble do the job of the multicast dicovery, and that by writing the adresses of the node for each peer manually. This is completely from my kees so Im not sure about it.

### Q14. Troubleshooting a ROS 2 system

A student starts Turtlesim and attempts to move the turtle using the following command.

```
ros2 topic pub --rate 10 /turtle/cmd_vel geometry_msgs/msg/Twist \
"{linear: {x: 2.0}, angular: {z: 1.0}}"
```

The terminal continuously displays publishing messages, but the turtle does not move.

The student investigates the system and obtains the following output.

```
$ ros2 topic list

/parameter_events
/rosout
/turtle/cmd_vel
/turtle1/cmd_vel
/turtle1/color_sensor
/turtle1/pose
```

&nbsp;

```
$ ros2 topic info /turtle/cmd_vel

Type: geometry_msgs/msg/Twist
Publisher count: 1
Subscription count: 0
```

&nbsp;

```
$ ros2 topic info /turtle1/cmd_vel

Type: geometry_msgs/msg/Twist
Publisher count: 0
Subscription count: 1
```

Answer the following questions.

1. Identify the problem.  
	- he should send to turtle1 not turtle
2. Why does ROS 2 allow the publisher to publish messages without reporting an error?  
	- publishing to a topic without any subsicriber is not an error in ROS2
3. Why was a new topic created?  
	- because a topic created when you eather have subsecriber or publisher to it
4. Write the corrected publishing command.  
	- ros2 topic pub --rate 10 /turtle1/cmd_vel geometry_msgs/msg/Twist \
"{linear: {x: 2.0}, angular: {z: 1.0}}"
5. Which command would you use to verify that messages are being received on the correct topic by a terminal subscriber?  
	- ros2 topic echo /turtle1/cmd_vel
6. Which command would you use to identify the names of the publishing and subscribing nodes?  
	- ros2 topic info /turtle1/cmd_vel --verbose
7. What would happen to the subscription count if you opened another terminal and executed `ros2 topic echo` on the correct topic?
	- it will increase by one, because the echo it self is a subscriber

---

### Q15. Final Practical Challenge – Multi-Robot Mission

You are responsible for controlling three autonomous turtles in the same simulation environment.

Your objective is to create, control, monitor and manage all three turtles using **ROS 2 terminal commands only**.

#### Mission 1 – Initialize the environment

Start Turtlesim and create the following configuration.
	- ros2 run turtlesim turtlesim_node

| Turtle    |       X |       Y |   Theta |
| :-------- | ------: | ------: | ------: |
| `turtle1` | Default | Default | Default |
| `robot2`  |     2.0 |     8.0 |     0.0 |
| `robot3`  |     8.0 |     2.0 |    1.57 |

&nbsp;

```
  Y
 11 ┌──────────────────────────────┐
    │                              │
  8 │     ► robot2                 │
    │                              │
  5 │              ► turtle1       │
    │                              │
  2 │                      ▲ robot3│
    │                              │
  0 └──────────────────────────────┘ X
    0     2        5       8      11
```


ros2 service call /spawn turtlesim_msgs/srv/Spawn "{x: 2.0, y: 8.0, theta: 0.0, name: 'robot2'}"
ros2 service call /spawn turtlesim_msgs/srv/Spawn "{x: 8.0, y: 2.0, theta: 1.57, name: 'robot3'}"
#### Mission 2 – Explore the system

- List all running nodes.  
	- ros2 node list
- List all topics and their message types.  
	- ros2 topic list -t
- List all available services.  
	- ros2 service list
- List all available actions.  
	- ros2 action list -t
- Explain whether spawning two additional turtles creates two additional ROS 2 nodes.
	- no because in turtlesim node each new turtle gets its own interfaces
```
saaid@autonomind:~$ ros2 node list
/turtlesim
saaid@autonomind:~$ ros2 topic list -t
/parameter_events [rcl_interfaces/msg/ParameterEvent]
/robot2/cmd_vel [geometry_msgs/msg/Twist]
/robot2/color_sensor [turtlesim_msgs/msg/Color]
/robot2/pose [turtlesim_msgs/msg/Pose]
/robot3/cmd_vel [geometry_msgs/msg/Twist]
/robot3/color_sensor [turtlesim_msgs/msg/Color]
/robot3/pose [turtlesim_msgs/msg/Pose]
/rosout [rcl_interfaces/msg/Log]
/turtle1/cmd_vel [geometry_msgs/msg/Twist]
/turtle1/color_sensor [turtlesim_msgs/msg/Color]
/turtle1/pose [turtlesim_msgs/msg/Pose]
saaid@autonomind:~$ ros2 service list
/clear
/kill
/reset
/robot2/set_pen
/robot2/teleport_absolute
/robot2/teleport_relative
/robot3/set_pen
/robot3/teleport_absolute
/robot3/teleport_relative
/spawn
/turtle1/set_pen
/turtle1/teleport_absolute
/turtle1/teleport_relative
/turtlesim/describe_parameters
/turtlesim/get_parameter_types
/turtlesim/get_parameters
/turtlesim/get_type_description
/turtlesim/list_parameters
/turtlesim/set_parameters
/turtlesim/set_parameters_atomically
saaid@autonomind:~$ ros2 action list -t
/robot2/rotate_absolute [turtlesim_msgs/action/RotateAbsolute]
/robot3/rotate_absolute [turtlesim_msgs/action/RotateAbsolute]
/turtle1/rotate_absolute [turtlesim_msgs/action/RotateAbsolute]

```
#### Mission 3 – Control the robots

Make the three turtles perform different movements simultaneously.

| Turtle    | Required movement                                 | Control method   | cmd                                                                                                      |
| :-------- | :------------------------------------------------ | :--------------- | -------------------------------------------------------------------------------------------------------- |
| `turtle1` | Manual movement                                   | Keyboard         | ros2 run turtlesim turtle_teleop_key                                                                     |
| `robot2`  | Continuous circular movement                      | Topic publishing | ros2 topic pub --rate 10 /robot2/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.0}, angular: {z: 1.0}}" |
| `robot3`  | Rotate to an absolute orientation of 3.14 radians | Action           | ros2 action send_goal /robot3/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback |
ros2 run rqt_graph rqt_graph
#### Mission 4 – Monitor the robots

Using separate terminals:

- Print the position of `robot2`.  
	- ros2 topic echo /robot2/pose
		x: 1.9028557538986206
		y: 8.003949165344238
		theta: -0.09726189821958542
		linear_velocity: 0.0
		angular_velocity: 0.0

- Measure the publishing frequency of its pose topic.  
	```
	saaid@autonomind:~ros2 topic hz /robot2/posese
	average rate: 62.526
		min: 0.015s max: 0.016s std dev: 0.00048s window: 62
	average rate: 62.497
		min: 0.015s max: 0.017s std dev: 0.00048s window: 124
	
	```
- Display the velocity commands sent to `turtle1`.  
	```
	saaid@autonomind:~ ros2 topic echo /turtle1/cmd_velel
	linear:
	  x: 2.0
	  y: 0.0
	  z: 0.0
	angular:
	  x: 0.0
	  y: 0.0
	  z: 0.0
	---
	linear:
	  x: 2.0
	  y: 0.0
	  z: 0.0
	angular:
	  x: 0.0
	  y: 0.0
	  z: 0.0
	
	```
- Monitor the action feedback of `robot3`.  
	- ros2 topic echo /robot3/rotate_absolute/_action/feedback
		```
		goal_id:
		  uuid:
		  - 106
		  - 197
		  - 247
		  - 186
		  - 123
		  - 116
		  - 68
		  - 179
		  - 156
		  - 196
		  - 68
		  - 51
		  - 83
		  - 202
		  - 239
		  - 56
		feedback:
		  remaining: 0.018000125885009766
		
		```
- Identify the publisher and subscriber of `robot2`'s velocity topic.
	```
	^Csaaid@autonomind:~ros2 topic info /robot2/cmd_vel --verbosese
	Type: geometry_msgs/msg/Twist
	
	Publisher count: 0
	
	Subscription count: 1
	
	Node name: turtlesim
	Node namespace: /
	Topic type: geometry_msgs/msg/Twist
	Topic type hash: RIHS01_9c45bf16fe0983d80e3cfe750d6835843d265a9a6c46bd2e609fcddde6fb8d2a
	Endpoint type: SUBSCRIPTION
	GID: 01.0f.6a.d1.1b.6e.43.82.00.00.00.00.00.00.2d.04
	QoS profile:
	  Reliability: RELIABLE
	  History (Depth): KEEP_LAST (7)
	  Durability: VOLATILE
	  Lifespan: Infinite
	  Deadline: Infinite
	  Liveliness: AUTOMATIC
	  Liveliness lease duration: Infinite
	
	```

#### Mission 5 – Recover and clean up

- Stop the continuous movement of `robot2`.  
	- ros2 topic pub --once /robot2/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
- Remove `robot3` without affecting the other turtles.  
	- ros2 service call /kill turtlesim/srv/Kill "{name: 'robot3'}"
- Clear all drawing trails.  
	- ros2 service call /clear std_srvs/srv/Empty "{}"
- Reset the simulation.
	- ros2 service call /reset std_srvs/srv/Empty "{}"

#### Mission 6 – Explain the architecture

Draw a ROS 2 communication diagram representing your solution before cleanup.
ros2 run rqt_graph rqt_graph
Your diagram must include:

- Nodes  
- Topics  
- Publishers  
- Subscribers  
- Service clients and servers  
- Action clients and servers  
- Direction of communication
![rqt gragh](rosgraph.jpeg)

Finally, explain how DDS supports communication between the different components.
	- DDS discover nodes and thier communication endpoints in the same ROS domain. It matches same topic publishers and subscribers and transports their messages
