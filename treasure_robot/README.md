# treasure_robot

面向 Bellator N176 寻宝机器人的 ROS 2 Jazzy + Gazebo Sim 功能包，包含 URDF 模型、`ros2_control` 差速驱动、Gazebo 仿真世界及传感器桥接。

## 编译

```bash
cd ~/ros2_ws
colcon build --packages-select treasure_robot
source install/setup.bash
```

## 运行 Gazebo 仿真（含 Foxglove 观测）

```bash
ros2 launch treasure_robot sim.launch.py
```

启动后会自动完成：加载 Gazebo 世界、生成机器人、启动 `ros2_control` 控制器栈，并启动 **Foxglove Bridge**（WebSocket 端口 `8765`）。若该端口已有 Bridge 在运行，则直接复用，不会重复启动。

### 使用 Foxglove Studio 观测（推荐）

1. 打开 Foxglove Studio（桌面版或 <https://app.foxglove.dev>），选择 **Open connection → Foxglove WebSocket**。
2. 连接地址填写 `ws://localhost:8765`。
3. 连接后即可订阅以下话题，进行图像、点云、IMU、里程计与 TF 的实时观测：

| 话题 | 类型 | 说明 |
| --- | --- | --- |
| `/camera/image_raw` | `sensor_msgs/msg/Image` | 车载相机图像 |
| `/camera/camera_info` | `sensor_msgs/msg/CameraInfo` | 相机内参 |
| `/scan` | `sensor_msgs/msg/LaserScan` | 激光雷达扫描 |
| `/imu/data` | `sensor_msgs/msg/Imu` | IMU 数据 |
| `/odom` | `nav_msgs/msg/Odometry` | 里程计 |
| `/joint_states` | `sensor_msgs/msg/JointState` | 关节状态 |
| `/tf`, `/tf_static` | `tf2_msgs/msg/TFMessage` | 坐标变换 |
| `/clock` | `rosgraph_msgs/msg/Clock` | 仿真时钟 |

> 图像及调试话题（`/camera/image_raw`、`/debug_image`、`/debug_image_2`、`/debug_image_3`）已在 Bridge 中配置为 `best_effort` QoS 白名单，可稳定显示。

### 仿真世界内容

- 10 m × 7 m 绿色静态平台，顶面高度 `z = 0.1 m`；
- 减速带位于 `(1.2, 0, 0.1)`；
- 梯形台阶坡位于 `(2.4, 0, 0.1)`；
- 小车生成于 `(0, 0, 0.1)`。

## 在 RViz2 中查看模型

```bash
ros2 launch treasure_robot view_car.launch.py
```

通过 `joint_state_publisher_gui` 的滑块可转动四个车轮，固定坐标系为 `base_footprint`。

## 控制小车运动

```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"

# 停止
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

常用检查命令：

```bash
ros2 control list_controllers
ros2 topic echo /odom
ros2 topic echo /joint_states
ros2 run tf2_tools view_frames
```

## 接口说明

- 输入：`/cmd_vel`（`geometry_msgs/msg/Twist`）
- 输出：`/odom`、`/joint_states`、`/tf`、`/imu/data`、`/camera/image_raw`、`/scan`
- `scripts/cmd_vel_odom_relay.py` 负责将标准 `/cmd_vel` 与 `/odom` 接口映射到 Jazzy 下控制器实际使用的话题。
- 坐标系：`odom -> base_footprint -> base_link -> car_body -> wheels`
- 车轮关节：
  - `left_front_wheel_joint`
  - `left_rear_wheel_joint`
  - `right_front_wheel_joint`
  - `right_rear_wheel_joint`

## 迁移到实物机器人

仿真使用 `gz_ros2_control/GazeboSimSystem`。迁移到实物时，只需将 `urdf/treasure_car_ros2_control.xacro` 中的 `<hardware>` 插件替换为真实的 `hardware_interface::SystemInterface` 实现，保持关节名、控制器 YAML、坐标系名称与话题不变；上层算法节点（如 A* 路径规划、OpenCV 视觉、导航）可继续复用同一套 ROS 2 接口。

## 目录结构

```text
urdf/     机器人描述文件与 ros2_control 接口
config/   controller_manager 与 diff_drive_controller 参数
launch/   sim.launch.py 与 view_car.launch.py
scripts/  cmd_vel_odom_relay.py 话题转发脚本
rviz/     RobotModel 显示配置
world/    Gazebo 世界、OBJ 网格与 Blender 源文件
backup/   本次配置修改前的原始 LinkForge 文件
```
