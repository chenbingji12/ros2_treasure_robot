# Treasure Robot (ROS 2 Jazzy + Gazebo Sim)

ROS 2 Jazzy + Gazebo Sim workspace for the Bellator N176 treasure-hunting robot.

## Demo

[Watch the demo video](docs/demo.mp4)

*Click the link above to play the demo in GitHub's built-in video player.*

## Packages

| Package | Description |
| --- | --- |
| `treasure_robot` | URDF, `ros2_control` interfaces, Gazebo world and launch files (see [README](treasure_robot/README.md)) |
| `treasure_robot_control` | Control nodes |
| `treasure_robot_interfaces` | Custom message / service definitions |
| `treasure_robot_sensor` | Sensor drivers and processing |

## Build

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

## Launch simulation

```bash
ros2 launch treasure_robot sim.launch.py
```

## Drive the car

```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

See [treasure_robot/README.md](treasure_robot/README.md) for full interfaces, frames and Gazebo world details.
