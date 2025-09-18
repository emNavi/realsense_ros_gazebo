# realsense_ros_gazebo

> 代码fork自[https://github.com/Tfly6/realsense_ros_gazebo](https://github.com/Tfly6/realsense_ros_gazebo)，并作了了一些修改。只保留了我们要使用的Realsense D435i。

本仓库提供 d435i 相机模型用于在 gazebo 中进行仿真模拟。将realsense相关信息使用rostopic发布出来。

## 1. 快速开始

在已经安装 ros、px4 环境的 ubuntu 20.04 上编译测试通过。并可以直接加入emnv_scene进行管理。

```bash
cd ~/catkin_ws/src/
git clone 
cd ..
catkin_make
```

你可以在编译完成后，在当前终端中通过指令快速查看是否编译成功。
```bash
source devel/setup.bash && roslaunch realsense_ros_gazebo simulation.launch
```

<p align="center">
  <img src="pictures/simulation.png" width = "400" />
</p>


你也可以输入以下命令,进行查看。

```bash
source devel/setup.bash && roslaunch realsense_ros_gazebo simulation_d435i_sdf.launch
```

<p align="center">
  <img src="pictures/simulation_D435i_sdf.png" width = "400" />
</p>


## 2. 环境配置

配置环境，赋值资源到emnv_scene中，可以在gazebo仿真中加载带有 D435i 的 iris 无人机。

- 确保编译生成的动态链接库 `librealsense_gazebo_plugin.so` 在`GAZEBO_PLUGIN_PATH`中，gazebo在启动时会自动加载这个库。（emnv_scene默认将`devel/lib`文件夹添加到`GAZEBO_PLUGIN_PATH`中）
- 复制相机模型 realsense_d435i 、飞机模型 iris_d435i 文件到 emnv_scene 的对应文件夹下，gazebo在启动时会自动加载emnv_scene的模型文件。（emnv_scene默认将`emnv_scene/models/robots`和`emnv_scene/models/sensors`这两个文件夹添加到`GAZEBO_MODEL_PATH`中）


## 3. ROS话题发布
```bash
/camera/color/camera_info
/camera/color/image_raw
/camera/depth/camera_info
/camera/depth/image_raw
/camera/imu
/camera/infra1/camera_info
/camera/infra1/image_raw
/camera/infra2/camera_info
/camera/infra2/image_raw
```