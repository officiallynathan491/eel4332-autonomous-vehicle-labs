# Lab 1 Answers - Nathan Lloyd - Intro to Autonomous Vehicles - Fall 2026

## Recorded Measurements

1. Measured `/chatter` publication rate: The measured '/chatter' publication rate is 1.000 Hz.

2. Measured `/practice/count` rate with `rate_hz:=5.0`: The measured '/practice/count' rate with 'rate_hz:=5.0' is 5 Hz. 

3. Measured `/practice/count` rate with `rate_hz:=2.0`: The measured '/practice/count' rate with 'rate_hz:=2.0' is 2 Hz.

4. Original red-box pose: The orginal pose given by x(m), y(m), z(m), roll(rad), pitch(rad), yaw(rad) is 0.00, 0.00, 1.50, 0.00, 0.00, 0.00, respectively. 

5. Modified red-box pose: The modified pose given by x(m), y(m), z(m), roll(rad), pitch(rad), yaw(rad) is -1.00, 0.00, 1.50, 0.00, 0.00, 0.00, respectively. 

6. Observation of simulation time while Gazebo was playing and paused: What I observed as it relates to the simulation time while Gazebo was playing was that the simulation time freezed as the simulation was paused, however, once the simulation was ran, the simualtion time began to run as well. 

(Part 2 Response Question) Two or three sentences explaining the different jobs of Gazebo, ROS 2, and RViz2: Gazebo is th erobot simulator that creates the virtual world, physics, and sensor data that the robot experiences. ROS 2 is the software system that handles communication, control, and decision-making for the robot. RViz2 is the visualization tool that lets you see ROS data, like the sensor reading adn robot movement, so what the robot is doing can be understood. 

## Engineering Questions

1. In your own words, distinguish a ROS topic, service, action, and parameter. Give one appropriate use for each. A ROS topic is a continuous publish-subscribe channel used for streaming data such as sensor readings or robot state. Messages flow one way, and the nodes can join or leave at any time. A ROS service is different because it provides a synchronous request-response interaction that is useful for discrete operations like spawning a model or resetting a simulation. A ROS action extends the service concept into long-running tasks, allowing feedback and cancellation during operations such as navigation or manipulation. A ROS parameter is a stored configuration value inside a node, used to control behavior like update rates or frame IDs without modyfying code. Each of the mechanism described fit different communication needs: topics for streaming, services for quick commands, actions for extended tasks, and parameters for configuration. To summarize, a ROS topic is just a stream of messages going out all the times, like a sensor constantly sending data. A ROS service is a one-time question and answer that is used when you need something done right now. A ROS action is for longer tasks that need updates, like moving a robot to a goal. A ROS parameter is simply a strored setting that a node uses, like a number that controls how fact something updates. 

2. Why must a newly built workspace be sourced before `ros2 run` or `ros2 launch` can find its packages? The new workspace must be sourced becuase ROS 2 doesn't automatically know that the new package exist. As such, sourcing udpates in the environment is done so ROS can 'see' the things that was just built, in other words, it allows 'ros2 run' and 'ros2 launch' to find them. 

3. What evidence showed that Gazebo Transport and the ROS graph are separate communication systems? Gazebo and ROS2 were shown to be separate becuase Gazebo listed its own topics, but ROS didn't show any of them until a bridge was running. This proved that they use different communication systems and don't share data unless something connects them.

4. What did the `/clock` bridge do? What happened on the ROS side when the bridge stopped? The '/clock' bridge took the simulation time from Gazebo and passed it into ROS so ROS could run using simulated time. When the bridge stopped, ROS stopped receiving time updates, and ROS time froze or switched back to normal computer time. 

5. Explain how the measured message rates changed when the launch argument changed. The message rate chanegd directly with the launch arguement that was adjusted. When the arguement was set to a higher value, Gazebo published the messages faster, and the ROS topic measured showed a higher Hz. But, when the arguement was lowered, Gazebo slowed its publishing, and the ROS topic rate dropped to a lower Hz. To summarize, the launch arguement acted as a speed control, in which, increasing the Hz increased the message frequency, and decreasing the Hz decreased the frequency.  
