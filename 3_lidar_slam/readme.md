# 实验四 基于激光雷达的室内建图  

## 4.1实验目的  
掌握Gazebo软件的使用与编程；  
掌握gmapping软件包的使用；  
掌握激光雷达的室内建图。  

## 4.2实验设备  
雷达模块一台；  
无线键鼠一套；  
显示器一套。  

## 4.3实验原理  
Gmapping 是一种基于粒子滤波器的同步定位与地图构建（SLAM）算法，用于移动机器人在未知环境中同时构建地图和定位自身位置。SLAM 是机器人自主导航中的关键问题之一，Gmapping 提供了一种有效的解决方案，特别适用于二维环境中的激光扫描仪数据。  

### 4.3.1 SLAM (Simultaneous Localization and Mapping)  
同步定位与地图构建：机器人在未知环境中移动时，需要同时构建环境的地图并确定自己的位置。  

### 4.3.2粒子滤波器 (Particle Filter)  
基于样本的估计方法：通过多个假设（粒子）来表示机器人的可能位置和姿态，每个粒子都有一个权重，表示其置信度。  
迭代更新：每次传感器数据更新时，粒子滤波器会根据运动模型和观测模型更新粒子分布和权重。  
Gmapping 的工作原理：  
初始化：  
机器人在未知环境中开始探索，粒子滤波器初始化若干个粒子，这些粒子在初始位置附近随机分布。  
运动更新 (Motion Update)：  
当机器人移动时，根据运动模型（通常是轮式里程计数据），预测每个粒子的下一位置。  
观测更新 (Observation Update)*：  
机器人获取激光扫描数据，将其与每个粒子对应的位置上的地图进行匹配，计算匹配度来更新粒子的权重。  
重采样 (Resampling)：  
根据粒子的权重，进行重采样，生成新的粒子集，以保留高权重的粒子，去除低权重的粒子。  
地图更新 (Map Update)：  
根据高权重粒子的位置信息，更新机器人构建的环境地图。  
Gmapping 的优点：  
高效：Gmapping 在计算资源有限的情况下能够有效地处理激光扫描数据，构建高质量的地图。  
精度高：通过粒子滤波器的方法，能够在噪声较大的数据中保持较高的定位和地图构建精度。  
适应性强：能够处理动态环境中的变化，适用于多种移动机器人平台。  
Gmapping 的应用  
Gmapping 被广泛应用于移动机器人自主导航中，特别是在以下场景：  
室内服务机器人：如送货机器人、清洁机器人，通过 Gmapping 构建室内地图，实现自主导航。  
研究与开发：许多机器人研究团队和开发者使用 Gmapping 作为基础算法，进行自主导航相关的研究和开发。  
Gmapping 是一个非常强大且实用的 SLAM 算法，广泛应用于机器人自主导航和环境建图任务中。通过结合粒子滤波器的方法，Gmapping 能够在复杂的环境中实现高效、精确的同步定位与地图构建。  

## 4.4实验步骤和内容  

### 4.4.1仿真环境下机器人建图（此处选用较常见的gmapping）  
#### （1）准备工作  
1安装 gmapping 包（用于构建地图）：  
sudo apt install ros-<ROS版本>-gmapping  
1安装地图服务包（用于保存与读取地图）：  
sudo apt install ros-<ROS版本>-map-server  
1安装 navigation 包（用于定位以及路径规划）：  
sudo apt install ros-<ROS版本>-navigation  
1新建功能包，并导入依赖：  
gmapping map_server amcl move_base  
#### （2）gmapping使用  
1）编写gmapping节点相关launch文件  
```xml
<launch>  
<!-- 仿真环境下，将该参数设置为 true -->  
<param name="use_sim_time" value="true"/>  
<!-- gmapping 节点 -->  
<node pkg="gmapping" type="slam_gmapping" name="slam_gmapping" output="screen">  
<!-- 设置雷达话题 -->  
<remap from="scan" to="scan"/>  
<!-- 关键参数：坐标系 -->  
<param name="base_frame" value="base_footprint"/> <!-- 底盘坐标系 -->  
<param name="map_frame" value="map"/> <!-- 地图坐标系 -->  
<param name="odom_frame" value="odom"/> <!-- 里程计坐标系 -->  
<param name="map_update_interval" value="5.0"/>  
<param name="maxUrange" value="16.0"/>  
<param name="sigma" value="0.05"/>  
<param name="kernelSize" value="1"/>  
<param name="lstep" value="0.05"/>  
<param name="astep" value="0.05"/>  
<param name="iterations" value="5"/>  
<param name="lsigma" value="0.075"/>  
<param name="ogain" value="3.0"/>  
<param name="lskip" value="0"/>  
<param name="srr" value="0.1"/>  
<param name="srt" value="0.2"/>  
<param name="str" value="0.1"/>  
<param name="stt" value="0.2"/>  
<param name="linearUpdate" value="1.0"/>  
<param name="angularUpdate" value="0.5"/>  
<param name="temporalUpdate" value="3.0"/>  
<param name="resampleThreshold" value="0.5"/>  
<param name="particles" value="30"/>  
<param name="xmin" value="-50.0"/>  
<param name="ymin" value="-50.0"/>  
<param name="xmax" value="50.0"/>  
<param name="ymax" value="50.0"/>  
<param name="delta" value="0.05"/>  
<param name="llsamplerange" value="0.01"/>  
<param name="llsamplestep" value="0.01"/>  
<param name="lasamplerange" value="0.005"/>  
<param name="lasamplestep" value="0.005"/>  
</node>  
<!-- 启动 rviz -->  
<node pkg="joint_state_publisher" name="joint_state_publisher" type="joint_state_publisher" />  
<node pkg="robot_state_publisher" name="robot_state_publisher" type="robot_state_publisher" />  
<!-- <node pkg="rviz" type="rviz" name="rviz" args="-d $(find nav_demo)/config/nav.rviz" /> -->  
<node pkg="rviz" type="rviz" name="rviz" args="-d $(find test_04)/config/nav_test.rviz" />  
</launch>  
```
2）执行  
1、先启动Gazebo仿真环境  
2、再启动地图绘制的launch文件  
roslaunch 包名 launch文件名  
3、启动键盘键盘控制节点，用于控制机器人运动建图  
$ rosrun teleop_twist_keyboard teleop_twist_keyboard.py  
4、在rviz中添加组件，显示栅格地图  
5、最后，就可以通过键盘控制gazebo中的机器人运动，同时，在rviz中可以显示gmapping发布的栅格地图数据了  
#### （3）地图服务  
上面已经实现通过gmapping构建地图并在rviz中显示了地图，但是此时的地图数据是保存在内存中的，当节点关闭时，数据也会被一并释放，我们需要将栅格地图序列化到的磁盘以持久化存储，后期还要通过反序列化读取磁盘的地图数据再执行后续操作。在ROS中，地图数据的序列化与反序列化可以通过map_server功能包实现。  
1）map_server使用之地图保存节点（map_saver）  
```xml
<launch>  
<arg name="filename" value="$(find test_04)/map/nav" />  
<node name="map_save" pkg="map_server" type="map_saver" args="-f $(arg filename)" />  
</launch>  
```
SLAM建图完毕后，执行该launch文件即可。  
2）地图读取  
通过map_server的map_server节点可以读取栅格地图数据，编写launch文件如下：  
```xml
<launch>  
<!-- 设置地图的配置文件 -->  
<arg name="map" default="nav.yaml" />  
<!-- 运行地图服务器，并且加载设置的地图-->  
<node name="map_server" pkg="map_server" type="map_server" args="$(find test_04)/map/$(arg map)"/>  
</launch>  
```
其中参数是地图描述文件的资源路径，执行该launch文件，该节点会发布话题：map(nav_msgs/OccupancyGrid)  

### 4.4.2 MOWEN机器人实物建图（此处选用较常见的gmapping）  
MOWEN机器人是四轮差速底盘，编码器的信息收集后转换成里程计信息会有比较大的误差，并且MOWEN机器人质量较重，在摩擦力较大的地面上，在旋转的过程中，里程计的信息会相当的不准。所以目前用的是激光里程计，底盘就只负责接收速度指令。  
激光里程计现在用的是rf2o_laser_odometry功能包，在机器人中已经配置过，进入以下路径newznzc_ws/src/car_bringup/launch，打开里面的gmapping文件，打开这个文件进行相关的参数修改就可以进行gmapping建图。与此同时运行键盘控制小车的程序，通过键盘使小车运动建图。  
#### （1）编写launch文件  
1）gmapping.launch  
```xml
<launch>  
<!-- 加载雷达 -->  
<include file="$(find lslidar_driver)/launch/lslidar_serial.launch" />  
<!-- 加载机器人模型-->  
<include file="$(find mowen)/launch/display.launch" />  
<include file="$(find wit_ros_imu)/launch/wit_imu.launch" />  
  
<!-- 启动rviz -->  
<node pkg="rviz" type="rviz" name="rviz"  
args="-d $(find car_bringup)/rviz/demo_gmapping.rviz"/>  
  
<!-- 启动rf2o_laser_odometry -->  
<node pkg="rf2o_laser_odometry" type="rf2o_laser_odometry_node" name="rf2o_laser_odometry" output="screen">  
<param name="laser_scan_topic" value="/scan"/>  
<param name="odom_topic" value="/odom_raw" />  
<param name="publish_tf" value="false" />  
<param name="base_frame_id" value="base_footprint"/>  
<param name="odom_frame_id" value="/odom" />  
<param name="init_pose_from_topic" value="" />  
<param name="freq" value="10.0"/>  
<param name="verbose" value="true" />  
</node>  
  
<!-- 扩展卡尔曼数据融合 -->  
<!-- Extended Kalman data fusion -->  
<node pkg="robot_localization" type="ekf_localization_node" name="ekf_localization" output="screen">  
<remap from="odometry/filtered" to="odom"/>  
<remap from="/imu0" to="/wit/imu"/>  
<remap from="/odom0" to="odom_raw"/>  
<param name="odom_frame" value="/odom"/>  
<param name="world_frame" value="/odom"/>  
<param name="base_link_frame" value="/base_footprint"/>  
<rosparam command="load" file="$(find car_bringup)/param/robot_localization.yaml"/>  
</node>  
  
<!-- 启动gmapping -->  
<node pkg="gmapping" type="slam_gmapping" name="slam_gmapping">  
<param name="map_update_interval" value="5"/>  
<param name="maxUrange" value="8.0"/>  
<param name="sigma" value="0.05"/>  
<param name="kernelSize" value="1.0"/>  
<param name="lstep" value="0.05"/>  
<param name="astep" value="0.05"/>  
<param name="iterations" value="5.0"/>  
<param name="lsigma" value="0.075"/>  
<param name="ogain" value="3.0"/>  
<param name="lskip" value="0.0"/>  
<param name="minimumScore" value="4.0"/>  
<param name="srr" value="0.1"/>  
<param name="srt" value="0.2"/>  
<param name="str" value="0.1"/>  
<param name="stt" value="0.2"/>  
<param name="linearUpdate" value="0.5"/>  
<param name="angularUpdate" value="0.0436"/>  
<param name="temporalUpdate" value="-1.0"/>  
<param name="resampleThreshold" value="0.5"/>  
<param name="particles" value="8.0"/>  
<param name="xmin" value="-1.0"/>  
<param name="ymin" value="-1.0"/>  
<param name="xmax" value="1.0"/>  
<param name="ymax" value="1.0"/>  
<param name="delta" value="0.02"/>  
<param name="llsamplerange" value="0.01"/>  
<param name="llsamplestep" value="0.01"/>  
<param name="lasamplerange" value="0.005"/>  
<param name="lasamplestep" value="0.005"/>  
</node>  
</launch>  
```
2）nav02_map_save.launch  
```xml
<launch>  
<arg name="filename" value="$(find nav_demo)/map/mymap" />  
<node name="map_save" pkg="map_server" type="map_saver" args="-f $(arg filename)" />  
</launch>  
```
#### （2）执行  
1）找到newznzc_ws/src/car_bringup/launch找到gmapping.launch文件，在终端打开输入：  
roslaunch gmapping.launch  
2）用遥控器控制小车移动实现室内全局地图构建  
3）或者启动键盘控制小车移动建图，在用键盘控制小车移动之前，需要先连接小车的底盘端，进入以下路径newznzc_ws/src/car_bringup/scripts找到newt.py文件，在终端打开输入：  
python newt.py  
连接上小车底盘后，进入以下路径newznzc_ws/src/mbot_teleop/scripts找到mbot_teleop.py文件，在终端打开输入：  
python mbot_teleop.py  
4）在将地图建完后，需要保存地图，进入newznzc_ws/src/nav_demo/launch路径找到nav02_map_save.launch文件，在终端打开输入：  
roslaunch nav02_map_save.launch  

## 4.5实验总结  
通过本次实验，学生可以掌握Gazebo软件的使用与编程与gmapping软件包的使用，以及激光雷达的室内建图。  

## 4.6实验参考结果  
仿真环境下机器人建图结果如下图所示  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251607855-382ededc-2ad1-4e61-b0dc-8a1793183674.png?x-oss-process=image%2Fformat%2Cwebp)

  
MOWEN机器人实物建图结果如下图所示  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251608165-8fb9bf0e-b56e-4719-ad51-9cd15b7c640c.png?x-oss-process=image%2Fformat%2Cwebp)

  
  
  
  
