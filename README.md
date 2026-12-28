# 寻宝机器人（ROS 2 Jazzy + Gazebo Sim）

面向 Bellator N176 寻宝机器人的 ROS 2 Jazzy + Gazebo Sim 工作空间，包含 URDF 建模、`ros2_control` 差速驱动、Gazebo 仿真环境及相关感知与控制接口。

## 效果演示

![演示动图](docs/demo.gif)

[观看高清完整录屏（MP4）](docs/demo.mp4)

## 功能包

| 功能包 | 说明 |
| --- | --- |
| `treasure_robot` | URDF 模型、`ros2_control` 接口、Gazebo 世界与启动文件（详见 [README](treasure_robot/README.md)） |
| `treasure_robot_control` | 控制节点 |
| `treasure_robot_interfaces` | 自定义消息 / 服务接口 |
| `treasure_robot_sensor` | 传感器驱动与数据处理 |

## 编译

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

## 启动仿真

```bash
ros2 launch treasure_robot sim.launch.py
```

## 控制小车运动

```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

完整的接口、坐标系（TF）与 Gazebo 世界说明见 [treasure_robot/README.md](treasure_robot/README.md)。
