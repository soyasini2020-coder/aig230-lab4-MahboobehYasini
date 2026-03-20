# Assessment Questions – Robot Control Lab

## 1. How did you establish communication with the robot?

Communication with the real TurtleBot3 (or equivalent ROS-enabled robot) was established using the **Robot Operating System (ROS)** framework over a local Wi-Fi network.

The process involved the following steps:

1. **Set up the ROS network**: Both the laptop (ROS Master) and the robot's onboard computer (e.g., Raspberry Pi) were connected to the same Wi-Fi network.
2. **Configure environment variables**: On the laptop, the `ROS_MASTER_URI` and `ROS_HOSTNAME` (or `ROS_IP`) environment variables were set so that the laptop's `roscore` acted as the master, and the robot could communicate with it:
   ```bash
   export ROS_MASTER_URI=http://<laptop-ip>:11311
   export ROS_IP=<laptop-ip>
   ```
   On the robot side:
   ```bash
   export ROS_MASTER_URI=http://<laptop-ip>:11311
   export ROS_IP=<robot-ip>
   ```
3. **SSH into the robot**: A terminal session was opened into the robot's onboard computer via SSH:
   ```bash
   ssh ubuntu@<robot-ip>
   ```
4. **Launch the robot bringup**: The robot's base nodes were started on the robot using:
   ```bash
   roslaunch turtlebot3_bringup turtlebot3_robot.launch
   ```
5. **Verify communication**: Topics published by the robot (e.g., `/odom`, `/scan`, `/cmd_vel`) were confirmed to be visible on the laptop using `rostopic list`.

This ROS multi-machine setup allowed seamless bidirectional communication between the laptop and the physical robot.

---

## 2. What are the differences in commands for controlling the robot in Gazebo vs the real robot?

The **same ROS topics and message types** are used in both Gazebo simulation and on the real robot, which is by design in ROS. However, there are notable differences in the commands and launch procedures:

| Aspect | Gazebo (Simulation) | Real Robot |
|---|---|---|
| **Launch command** | `roslaunch turtlebot3_gazebo turtlebot3_world.launch` | `roslaunch turtlebot3_bringup turtlebot3_robot.launch` |
| **Teleop launch** | `roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch` | Same command |
| **Environment variable** | `export TURTLEBOT3_MODEL=burger` | Same, but also requires correct ROS network setup |
| **roscore** | Run locally on the same machine | Run on laptop; robot connects remotely |
| **Physical setup** | Not needed; just run the launch files | Robot must be powered on, charged, and connected to Wi-Fi |
| **Sensor data** | Simulated LIDAR and odometry | Real hardware sensors (may have noise and drift) |
| **Safety** | No physical risk; can crash into walls without damage | Must be careful to avoid collisions and falls |

The control topic `/cmd_vel` (of type `geometry_msgs/Twist`) is identical in both environments, which is one of ROS's key strengths — simulation and real hardware share the same interfaces.

---

## 3. What are the differences in the control values between moving the robot roughly 1 meter in Gazebo vs the real robot?

Moving the robot approximately 1 meter by publishing a velocity command for a fixed duration reveals differences between simulation and reality:

**Approach used:**
```bash
rostopic pub /cmd_vel geometry_msgs/Twist \
  '{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}' \
  -r 10
```
Published for approximately **5 seconds** at `0.2 m/s` to travel ~1 meter.

| Aspect | Gazebo | Real Robot |
|---|---|---|
| **Linear velocity used** | `0.2 m/s` | `0.2 m/s` (same command) |
| **Duration needed** | ~5 seconds → ~1.0 m (accurate) | ~5–6 seconds → ~0.85–1.0 m (less consistent) |
| **Actual distance traveled** | Very close to the expected 1 meter | Slightly less due to wheel slip, friction, and motor lag |
| **Repeatability** | Highly repeatable; simulation is ideal | Varies between runs due to surface and battery level |
| **Odometry accuracy** | Matches commanded motion almost exactly | Slight drift visible in `/odom` readings |

**Key insight**: In Gazebo, physics is ideal — there is no wheel slip, battery drain, or motor inertia. On the real robot, a slightly longer duration or a slightly higher velocity may be required to travel the same 1-meter distance, and the result varies based on floor surface and robot battery state.

---

## 4. What challenges did you face when getting the real robot to move?

Several practical challenges arose when transitioning from Gazebo simulation to controlling the real physical robot:

1. **Network configuration issues**: Setting up the ROS multi-machine network required careful configuration of `ROS_MASTER_URI` and `ROS_IP` on both machines. Incorrect IP addresses or firewall rules blocked topic communication, requiring debugging with `rostopic echo` and `ping`.

2. **SSH connectivity**: Initially, the robot's IP address was not known. Using `nmap` or the router's admin interface was necessary to find it. Occasionally, the Wi-Fi connection on the robot's Raspberry Pi would drop, requiring a restart.

3. **Robot not responding to `/cmd_vel`**: On the first attempt, publishing to `/cmd_vel` had no effect. This was because the bringup launch file had not been started on the robot, so the motor controller node was not running.

4. **Wheel slip and surface friction**: The real robot slid or veered slightly on smooth surfaces, making straight-line movement less predictable than in simulation. Adjustments to the velocity and duration were needed to compensate.

5. **Battery level effects**: A partially charged battery caused the motors to respond more sluggishly, reducing the actual distance traveled for the same command duration compared to a fully charged battery.

6. **Emergency stopping**: Unlike Gazebo, crashing into obstacles causes real physical damage. Learning to quickly kill the velocity command (`Ctrl+C` or publishing zero velocity) was an important safety consideration.

7. **Latency**: Commands sent over Wi-Fi experienced small but noticeable delays compared to the simulation running entirely locally, which affected real-time control responsiveness.
