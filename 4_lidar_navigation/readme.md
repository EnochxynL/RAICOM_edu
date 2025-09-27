
# 实验五 基于激光雷达的室内导航  

## 5.1实验目的  
掌握移动机器人定位与路径规划方法；  
掌握ROS中ACML节点的使用方法；  
掌握navigation软件包的使用方法。  

## 5.2实验设备  
雷达模块一台；  
无线键鼠一套；  
显示器一套。  

## 5.3实验原理  

### 5.3.1仿真环境下机器人定位  
在ROS的导航功能包集navigation中提供了amcl功能包，用于实现导航中的机器人定位。  
在上个实验中我们已经安装了navigation包，amcl已经被集成到了navigation包中。  
#### （1）amcl使用  
1）编写amcl节点相关的launch文件  
关于launch文件的实现，在amcl功能包下的example目录已经给出了示例，可以作为参考，具体实现：  
$ roscd amcl  
$ ls examples  
该目录下会列出两个文件：amcl_diff.launch和amcl_omni.launch文件，前者适用于差分移动机器人，后者适用于全向移动机器人，可以按需选择，此处参考前者，新建 launch 文件，复制amcl_diff.launch文件内容并修改如下：  
```xml
<launch>  
<node pkg="amcl" type="amcl" name="amcl" output="screen">  
<!-- Publish scans from best pose at a max of 10 Hz -->  
<param name="odom_model_type" value="diff"/>  
<param name="odom_alpha5" value="0.1"/>  
<param name="transform_tolerance" value="0.2" />  
<param name="gui_publish_rate" value="10.0"/>  
<param name="laser_max_beams" value="30"/>  
<param name="min_particles" value="500"/>  
<param name="max_particles" value="5000"/>  
<param name="kld_err" value="0.05"/>  
<param name="kld_z" value="0.99"/>  
<param name="odom_alpha1" value="0.2"/>  
<param name="odom_alpha2" value="0.2"/>  
<!-- translation std dev, m -->  
<param name="odom_alpha3" value="0.8"/>  
<param name="odom_alpha4" value="0.2"/>  
<param name="laser_z_hit" value="0.5"/>  
<param name="laser_z_short" value="0.05"/>  
<param name="laser_z_max" value="0.05"/>  
<param name="laser_z_rand" value="0.5"/>  
<param name="laser_sigma_hit" value="0.2"/>  
<param name="laser_lambda_short" value="0.1"/>  
<param name="laser_lambda_short" value="0.1"/>  
<param name="laser_model_type" value="likelihood_field"/>  
<!-- <param name="laser_model_type" value="beam"/> -->  
<param name="laser_likelihood_max_dist" value="2.0"/>  
<param name="update_min_d" value="0.2"/>  
<param name="update_min_a" value="0.5"/>  
<!-- 设置坐标系：map odom 机器人基坐标系 -->  
<param name="odom_frame_id" value="odom"/>  
<param name="base_frame_id" value="base_footprint"/>  
<param name="global_frame_id" value="map"/>  
  
<param name="resample_interval" value="1"/>  
<param name="transform_tolerance" value="0.1"/>  
<param name="recovery_alpha_slow" value="0.0"/>  
<param name="recovery_alpha_fast" value="0.0"/>  
</node>  
</launch>  
```
2）编写测试launch文件  
amcl节点是不可以单独运行的，运行amcl节点之前，需要先加载全局地图，然后启动rviz显示定位结果，上述节点可以集成进launch文件，内容示例如下：  
```xml
<!-- 测试 amcl 文件 -->  
<launch>  
<!-- 加载地图服务 -->  
<include file="$(find test_04/launch/nav_map_server.launch" />  
<!-- 启动 AMCL 节点 -->  
<include file="$(find test_04)/launch/nav_amcl.launch" />  
<!-- 运行 rviz -->  
<node pkg="joint_state_publisher" name="joint_state_publisher" type="joint_state_publisher" />  
<node pkg="robot_state_publisher" name="robot_state_publisher" type="robot_state_publisher" />  
<node pkg="rviz" type="rviz" name="rviz" args="-d $(find test_04)/config/amcl.rviz" />  
</launch>  
```
当然，launch文件中地图服务节点和amcl节点中的包名、文件名需要根据自己的设置修改。  
3）执行  
1、启动Gazebo仿真环境；  
2、启动键盘控制节点：  
$ rosrun teleop_twist_keyboard teleop_twist_keyboard.py  
3、集成地图服务、amcl与rviz的launch文件；  
4、在启动的rviz中，添加RobotModel、Map组件，分别显示机器人模型与地图，添加posearray插件，设置topic为particlecloud来显示amcl预估的当前机器人的位姿，箭头越是密集，说明当前机器人处于此位置的概率越高；  
1通过键盘控制机器人运动，会发现posearray也随之而改变。  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251608482-419b01a0-438f-43cc-b792-5518f6887868.png?x-oss-process=image%2Fformat%2Cwebp)

  

### 5.3.2仿真环境下机器人的导航  
路径规划是导航中的核心功能之一，在ROS的导航功能包集navigation中提供了move_base功能包，用于实现此功能。  
1编写launch文件模板  
```xml
<launch>  
<node pkg="move_base" type="move_base" respawn="false" name="move_base" output="screen" clear_params="true">  
<rosparam file="$(find test_04)/param/costmap_common_params.yaml" command="load" ns="global_costmap" />  
<rosparam file="$(find test_04)/param/costmap_common_params.yaml" command="load" ns="local_costmap" />  
<rosparam file="$(find test_04)/param/local_costmap_params.yaml" command="load" />  
<rosparam file="$(find test_04)/param/global_costmap_params.yaml" command="load" />  
<rosparam file="$(find test_04)/param/base_local_planner_params.yaml" command="load" />  
</node>  
</launch> 
``` 
1配置文件  
[https://github.com/ROBOTIS-GIT/turtlebot3/tree/master/turtlebot3_navigation/param](https://github.com/ROBOTIS-GIT/turtlebot3/tree/master/turtlebot3_navigation/param)  
到上述网站下载配置文件使用，并在在功能包下新建param目录，复制下载的文件到此目录：costmap_common_params_burger.yaml、local_costmap_params.yaml、global_costmap_params.yaml、base_local_planner_params.yaml，并将costmap_common_params_burger.yaml 重命名为：costmap_common_params.yaml。  
1）costmap_common_params.yaml  
该文件是move_base在全局路径规划与本地路径规划时调用的通用参数，包括：机器人的尺寸、距离障碍物的安全距离、传感器信息等。  
配置参考如下：  
```yaml
#机器人几何参，如果机器人是圆形，设置 robot_radius,如果是其他形状设置 footprint  
robot_radius: 0.12 #圆形  
# footprint: [[-0.12, -0.12], [-0.12, 0.12], [0.12, 0.12], [0.12, -0.12]] #其他形状  
obstacle_range: 3.0 # 用于障碍物探测，比如: 值为 3.0，意味着检测到距离小于 3 米的障碍物时，就会引入代价地图  
raytrace_range: 3.5 # 用于清除障碍物，比如：值为 3.5，意味着清除代价地图中 3.5 米以外的障碍物  
#膨胀半径，扩展在碰撞区域以外的代价区域，使得机器人规划路径避开障碍物inflation_radius: 0.2  
#代价比例系数，越大则代价值越小  
cost_scaling_factor: 3.0  
#地图类型  
map_type: costmap  
#导航包所需要的传感器  
observation_sources: scan  
#对传感器的坐标系和数据进行配置。这个也会用于代价地图添加和清除障碍物。例如，你可以用激光雷达传感器用于在代价地图添加障碍物，再添加kinect用于导航和清除障碍物。  
scan: {sensor_frame: laser, data_type: LaserScan, topic: scan, marking: true, clearing: true}  
```
2）global_costmap_params.yaml  
```yaml
该文件用于全局代价地图参数设置：  
global_costmap:  
global_frame: map #地图坐标系  
robot_base_frame: base_footprint #机器人坐标系  
# 以此实现坐标变换  
update_frequency: 1.0 #代价地图更新频率  
publish_frequency: 1.0 #代价地图的发布频率  
transform_tolerance: 0.5 #等待坐标变换发布信息的超时时间  
static_map: true # 是否使用一个地图或者地图服务器来初始化全局代价地图，如果不使用静态地图，这个参数为false.  
```
3）local_costmap_params.yaml  
该文件用于局部代价地图参数设置：  
```yaml
local_costmap:  
global_frame: odom #里程计坐标系  
robot_base_frame: base_footprint #机器人坐标系  
  
update_frequency: 10.0 #代价地图更新频率  
publish_frequency: 10.0 #代价地图的发布频率  
transform_tolerance: 0.5 #等待坐标变换发布信息的超时时间  
  
static_map: false #不需要静态地图，可以提升导航效果  
rolling_window: true #是否使用动态窗口，默认为false，在静态的全局地图中，地图不会变化  
width: 3 # 局部地图宽度 单位是 m  
height: 3 # 局部地图高度 单位是 m  
resolution: 0.05 # 局部地图分辨率 单位是 m，一般与静态地图分辨率保持一致  
```
4）base_local_planner_params  
基本的局部规划器参数配置，这个配置文件设定了机器人的最大和最小速度限制值，也设定了加速度的阈值：  
```yaml
TrajectoryPlannerROS:  
  
# Robot Configuration Parameters  
max_vel_x: 0.5 # X 方向最大速度  
min_vel_x: 0.1 # X 方向最小速速  
  
max_vel_theta: 1.0 #  
min_vel_theta: -1.0  
min_in_place_vel_theta: 1.0  
  
acc_lim_x: 1.0 # X 加速限制  
acc_lim_y: 0.0 # Y 加速限制  
acc_lim_theta: 0.6 # 角速度加速限制  
  
# Goal Tolerance Parameters，目标公差  
xy_goal_tolerance: 0.10  
yaw_goal_tolerance: 0.05  
  
# Differential-drive robot configuration  
# 是否是全向移动机器人  
holonomic_robot: false  
  
# Forward Simulation Parameters，前进模拟参数  
sim_time: 0.8  
vx_samples: 18  
vtheta_samples: 20  
sim_granularity: 0.05  
```
#### （3）launch文件集成  
如果要实现导航，需要集成地图服务、amcl、move_base与Rviz等，集成示例如下：  
```xml
<!-- 集成导航相关的 launch 文件 -->  
<launch>  
<!-- 地图服务 -->  
<include file="$(find test_04)/launch/nav_map_server.launch" />  
<!-- 启动AMCL节点 -->  
<include file="$(find test_04)/launch/nav_amcl.launch" />  
<!-- 运行move_base节点 -->  
<include file="$(find test_04)/launch/nav_path.launch" />  
<!-- 运行rviz -->  
<node pkg="joint_state_publisher" name="joint_state_publisher" type="joint_state_publisher" />  
<node pkg="robot_state_publisher" name="robot_state_publisher" type="robot_state_publisher" />  
<node pkg="rviz" type="rviz" name="rviz" args="-d $(find test_04)/config/nav_test.rviz" />  
</launch>  
```

## 5.4实验步骤和内容  

### 5.4.1 MOWEN机器人实物定位与导航  
利用navigation导航包来进行导航，主要包含move_base（代价地图和路径规划）和amcl（蒙特卡洛定位）。  
#### （1）配置文件参数  
1）costmap_common_params.yaml  
```yaml
#机器人几何参，如果机器人是圆形，设置 robot_radius,如果是其他形状设置 footprint  
#robot_radius: 0.12  
footprint: [[-0.26, -0.13], [-0.26, 0.13], [0.16, 0.13], [0.16, -0.13]]  
  
obstacle_range: 3.0 # 用于障碍物探测，比如: 值为 3.0，意味着检测到距离小于 3 米的障碍物时，就会引入代价地图  
raytrace_range: 3.5 # 用于清除障碍物，比如：值为 3.5，意味着清除代价地图中 3.5 米以外的障碍物  
  
#地图类型  
map_type: costmap  
#导航包所需要的传感器  
observation_sources: scan  
#对传感器的坐标系和数据进行配置。这个也会用于代价地图添加和清除障碍物。例如，你可以用激光雷达传感器用于在代价地图添加障碍物，再添加kinect用于导航和清除障碍物。  
scan: {sensor_frame: laser_link, data_type: LaserScan, topic: scan_filtered, marking: true, clearing: true}  
```
2）dwa_local_planner_params.yaml  
```yaml
DWAPlannerROS:  
# Robot Configuration Parameters - stdr robot ------------------------------------------  
# acc_lim_x:x方向的加速度绝对值  
# acc_lim_y:y方向的加速度绝对值,该值只有全向移动的机器人才需配置  
# acc_lim_th:旋转加速度的绝对值  
acc_lim_x: 0.5 # maximum is theoretically 2.0  
acc_lim_y: 0.5 # diff drive robot  
acc_lim_th: 2  
  
# max_trans_vel:平移速度最大值绝对值  
# min_trans_vel:平移速度最小值的绝对值  
# max_trans_vel: 0.5 #choose slightly less than the base's capability  
# min_trans_vel: 0.1 #this is the min trans velocity when there is negligible rotational velocity  
# trans_stopped_vel: 0.1  
  
# max_vel_x:x方向最大速度的绝对值  
# min_vel_x:x方向最小值绝对值,如果为负值表示可以后退  
# max_vel_y:y方向最大速度的绝对值  
# min_vel_y:y方向最小速度的绝对值  
max_vel_x: 0.2  
min_vel_x: -0.2  
max_vel_y: 0.15 #diff drive robot,don't need set vel_y  
min_vel_y: -0.15  
  
# max_rot_vel:最大旋转速度的绝对值  
# min_rot_vel:最小旋转速度的绝对值  
max_rot_vel: 0.5 #choose slightly less than the base's capability  
min_rot_vel: 0.3 #this is the min angular velocity when there is negligible translational velocity  
# rot_stopped_vel: 0.4  
  
# Goal Tolerance Parameters ---------------------------------------------------------------  
# yaw_goal_tolerance:到达目标点时偏行角允许的误差，单位弧度  
# xy_goal_tolerance:到达目标点时,在xy平面内与目标点的距离误差  
# latch_xy_goal_tolerance:设置为true,如果到达容错距离内,机器人就会原地旋转,即使转动是会跑出容错距离外  
yaw_goal_tolerance: 0.1 # 0.1 rad = 5.7 degree  
xy_goal_tolerance: 0.05  
latch_xy_goal_tolerance: false  
  
# Forward Simulation Parameters ------------------------------------------------------------  
# sim_time:向前仿真轨迹的时间  
# sim_granularity:步长,轨迹上采样点之间的距离,轨迹上点的密集程度  
# vx_samples:x方向速度空间的采样点数  
# vy_samples:y方向速度空间采样点数  
# vth_samples:旋转方向的速度空间采样点数  
# controller_frequency:发送给底盘控制移动指令的频率  
sim_time: 1.8 # 1.7  
sim_granularity: 0.025  
vx_samples: 50 # default 3  
vy_samples: 1 # diff drive robot, there is only one sample  
vth_samples: 20 # 20  
  
# Trajectory Scoring Parameters ------------------------------------------------------------  
# path_distance_bias:定义控制器与给定路径接近程度的权重  
# goal_distance_bias:定义控制器与局部目标点的接近程度的权重  
# occdist_scale:定义控制器躲避障碍物的程度  
# stop_time_buffer:为防止碰撞,机器人必须提前停止的时间长度  
# scaling_speed:启动机器人底盘的速度  
# max_scaling_factor:最大缩放参数  
# publish_cost_grid:是否发布规划器在规划路径时的代价网格.如果设置为true,那么  
# 就会在~/cost_cloud话题上发布sensor_msgs/PointCloud2类型消息  
path_distance_bias: 90.0 # 32.0  
goal_distance_bias: 24.0 # 24.0  
occdist_scale: 0.3 # 0.01  
forward_point_distance: 0.325 # 0.325  
stop_time_buffer: 0.2 # 0.2  
scaling_speed: 0.2 # 0.25  
max_scaling_factor: 0.2 # 0.2  
publish_cost_grid: false  
  
# Oscillation Prevention Parameters ---------------------------------------------------------  
# oscillation_reset_dist:机器人运动多远距离才会重置振荡标记  
oscillation_reset_dist: 0.05 # default 0.05  
  
# Global Plan Parameters --------------------------------------------------------------------  
# prune_plan:机器人前进是是否清除身后1m外的轨迹  
prune_plan: true  
holonomic_robot: true  
```
3）global_costmap_params.yaml  
```yaml
global_costmap:  
global_frame: map #地图坐标系  
robot_base_frame: base_link #机器人坐标系  
# 以此实现坐标变换  
  
#膨胀半径，扩展在碰撞区域以外的代价区域，使得机器人规划路径避开障碍物  
inflation_radius: 0.075  
#代价比例系数，越大则代价值越小  
cost_scaling_factor: 10.0  
  
update_frequency: 1.0 #代价地图更新频率  
publish_frequency: 1.0 #代价地图的发布频率  
transform_tolerance: 0.5 #等待坐标变换发布信息的超时时间  
resolution: 0.02  
static_map: true # 是否使用一个地图或者地图服务器来初始化全局代价地图，如果不使用静态地图，这个参数为false.  
```
4）global_planner_params.yaml  
```yaml
GlobalPlanner:  
allow_unknown: false  
default_tolerance: 0.2  
visualize_potential: false  
use_dijkstra: true  
use_quadratic: true  
use_grid_path: false  
old_navfn_behavior: false  
  
lethal_cost: 253  
neutral_cost: 50  
cost_factor: 3.0  
publish_potential: true  
orientation_mode: 0  
orientation_window_size: 1  
  
# allow_unknown:是否允许规划器规划穿过未知区域的路径,只设计该参数为true还不行,还要在costmap_commons_params.yaml中设置track_unknown_space参数也为true才行.  
# default_tolerance：当设置的目的地被障碍物占据时,需要以该参数为半径寻找到最近的点作为新目的地点.  
# visualize_potential：是否显示从PointCloud2计算得到的势区域.  
# use_dijkstra：设置为true,将使用dijkstra算法,否则使用A*算法.  
# use_quadratic：设置为true,将使用二次函数近似函数,否则使用更加简单的计算方式,这样节省硬件计算资源.  
# use_grid_path：如果设置为true,则会规划一条沿着网格边界的路径,偏向于直线穿越网格,否则将使用梯度下降算法,路径更为光滑点.  
# old_navfn_behavior：若在某些情况下,想让global_planner完全复制navfn的功能,那就设置为true,但是需要注意navfn是非常旧的ROS系统中使用的,现在已经都用global_planner代替navfn了,所以不建议设置为true.  
# lethal_cost：致命代价值,默认是设置为253,可以动态来配置该参数.  
# neutral_cost：中等代价值,默认设置是50,可以动态配置该参数.  
# cost_factor：代价地图与每个代价值相乘的因子.  
# publish_potential：是否发布costmap的势函数.  
# orientation_mode：如何设置每个点的方向（None = 0,Forward = 1,Interpolate = 2,ForwardThenInterpolate = 3,Backward = 4,Leftward = 5,Rightward = 6）（可动态重新配置）.  
# orientation_window_size：根据orientation_mode指定的位置积分来得到使用窗口的方向.默认值1,可以动态重新配置.  
```
5）local_costmap_params.yaml  
```yaml
local_costmap:  
global_frame: odom #里程计坐标系  
robot_base_frame: base_link #机器人坐标系  
  
update_frequency: 10.0 #代价地图更新频率  
publish_frequency: 10.0 #代价地图的发布频率  
transform_tolerance: 0.5 #等待坐标变换发布信息的超时时间  
  
#膨胀半径，扩展在碰撞区域以外的代价区域，使得机器人规划路径避开障碍物  
inflation_radius: 0.05  
#代价比例系数，越大则代价值越小  
cost_scaling_factor: 3.0  
  
static_map: false #不需要静态地图，可以提升导航效果  
rolling_window: true #是否使用动态窗口，默认为false，在静态的全局地图中，地图不会变化  
width: 3.0 # 局部地图宽度 单位是 m  
height: 3.0 # 局部地图高度 单位是 m  
resolution: 0.02 # 局部地图分辨率 单位是 m，一般与静态地图分辨率保持一致  
```
6）move_base_params.yaml  
```yaml
#FileName: move_base_params.yaml  
#Copyright: 2016-2018 ROS小课堂www.corvin.cn  
#Author: corvin  
#Description:  
# move_base软件包的通用配置参数,现在依次解释每个参数意义:  
# shutdown_costmaps:当move_base在不活动状态时,是否关掉costmap.  
# controller_frequency:向底盘控制移动话题cmd_vel发送命令的频率.  
# controller_patience:在空间清理操作执行前,控制器花多长时间等有效控制下发.  
# planner_frequency:全局规划操作的执行频率.如果设置为0.0,则全局规划器仅  
# 在接收到新的目标点或者局部规划器报告路径堵塞时才会重新执行规划操作.  
# planner_patience:在空间清理操作执行前,留给规划器多长时间来找出一条有效规划.  
# oscillation_timeout:执行修复机制前,允许振荡的时长.  
# oscillation_distance:来回运动在多大距离以上不会被认为是振荡.  
# base_local_planner:指定用于move_base的局部规划器插件名称.  
# base_global_planner:指定用于move_base的全局规划器插件名称.  
  
shutdown_costmaps: false  
  
controller_frequency: 5.0  
controller_patience: 3.0  
  
planner_frequency: 1.0  
planner_patience: 5.0  
  
oscillation_timeout: 8.0  
oscillation_distance: 0.3  
  
base_local_planner: "dwa_local_planner/DWAPlannerROS"  
base_global_planner: "global_planner/GlobalPlanner"  
```
#### （2）编写launch文件  
1）nav02_map_save.launch  
```xml
<launch>  
<arg name="filename" value="$(find nav_demo)/map/mymap" />  
<node name="map_save" pkg="map_server" type="map_saver" args="-f $(arg filename)" />  
</launch>  
```
2）nav03_map_server.launch  
```xml
<launch>  
<!-- 设置地图的配置文件 -->  
<arg name="map" default="mymap.yaml" />  
<!-- 运行地图服务器，并且加载设置的地图-->  
<node name="map_server" pkg="map_server" type="map_server" args="$(find nav_demo)/map/$(arg map)"/>  
</launch>  
```
3）nav04_amcl.launch  
```xml
<launch>  
<node pkg="amcl" type="amcl" name="amcl" output="screen">  
<!-- Publish scans from best pose at a max of 10 Hz -->  
<param name="odom_model_type" value="diff"/>  
<param name="odom_alpha5" value="0.1"/>  
<remap from="scan" to="scan"/>  
<param name="gui_publish_rate" value="50.0"/>  
<param name="laser_max_range" value="14.0"/>  
<param name="laser_max_beams" value="180"/>  
<param name="min_particles" value="500"/>  
<param name="max_particles" value="2000"/>  
<param name="kld_err" value="0.05"/>  
<param name="kld_z" value="0.99"/>  
<param name="odom_alpha1" value="0.1"/>  
<param name="odom_alpha2" value="0.1"/>  
<!-- translation std dev, m -->  
<param name="odom_alpha3" value="0.1"/>  
<param name="odom_alpha4" value="0.1"/>  
<param name="laser_z_hit" value="0.5"/>  
<param name="laser_z_short" value="0.05"/>  
<param name="laser_z_max" value="0.05"/>  
<param name="laser_z_rand" value="0.5"/>  
<param name="laser_sigma_hit" value="0.2"/>  
<param name="laser_lambda_short" value="0.1"/>  
<param name="laser_model_type" value="likelihood_field"/>  
<!-- <param name="laser_model_type" value="beam"/> -->  
<param name="laser_likelihood_max_dist" value="2.0"/>  
<param name="update_min_d" value="0.2"/>  
<param name="update_min_a" value="0.2"/>  
  
<!-- 设置坐标系：map odom 机器人基坐标系 -->  
<param name="odom_frame_id" value="odom"/>  
<param name="base_frame_id" value="base_link"/>  
<param name="global_frame_id" value="/map"/>  
  
<param name="resample_interval" value="1"/>  
<param name="transform_tolerance" value="0.5"/>  
<param name="recovery_alpha_slow" value="0.0"/>  
<param name="recovery_alpha_fast" value="0.0"/>  
</node>  
</launch>  
```
4）nav05_path_dwa.launch  
```xml
<launch>  
  
<node pkg="move_base" type="move_base" respawn="false" name="move_base" output="screen" clear_params="true">  
<rosparam file="$(find nav_demo)/param/costmap_common_params.yaml" command="load" ns="global_costmap" />  
<rosparam file="$(find nav_demo)/param/costmap_common_params.yaml" command="load" ns="local_costmap" />  
<rosparam file="$(find nav_demo)/param/local_costmap_params.yaml" command="load" />  
<rosparam file="$(find nav_demo)/param/global_costmap_params.yaml" command="load" />  
  
<rosparam file="$(find nav_demo)/param/move_base_params.yaml" command="load" />  
<rosparam file="$(find nav_demo)/param/global_planner_params.yaml" command="load" />  
<rosparam file="$(find nav_demo)/param/dwa_local_planner_params.yaml" command="load" />  
</node>  
  
</launch>  
```
5）nav_c.launch  
```xml
<launch>  
<!-- 地图服务 -->  
<include file="$(find nav_demo)/launch/nav03_map_server.launch" />  
<!-- 加载雷达 -->  
<include file="$(find lslidar_driver)/launch/lslidar_serial.launch" />  
<!-- 加载机器人模型-->  
<include file="$(find mowen)/launch/display.launch" />  
<include file="$(find wit_ros_imu)/launch/wit_imu.launch" />  
<!--轮式里程计-->  
<node pkg="car_bringup" name="pubv" type="pubv.py" />  
<node pkg="car_bringup" type="base_node" name="odometry_publisher">  
<param name="odom_frame" type="string" value="odom"/>  
<param name="base_footprint_frame" type="string" value="base_footprint"/>  
<param name="linear_scale_x" type="double" value="1.0"/>  
<param name="linear_scale_y" type="double" value="1.0"/>  
<remap from="/sub_vel" to="/vel_raw"/>  
<remap from="/pub_odom" to="/odom"/>  
</node>  
<!-- 启动laser_scan_matcher -->  
<node pkg="laser_scan_matcher" type="laser_scan_matcher_node" name="laser_scan_matcher_node">  
<param name="fixed_frame" value = "odom"/>  
<param name="max_iterations" value="10"/>  
<param name="base_frame" value="base_footprint"/>  
<param name="use_odom" value="true"/>  
<param name="publy_pose" value="true"/>  
<param name="publy_tf" value="true"/>  
<param name="use_imu" value="true"/>  
<param name="use_vel" value="true"/>  
<remap from="/vel" to="/vel_raw"/>  
<remap from="/imu/data" to="/wit/imu"/>  
</node>  
<!-- 启动AMCL节点 -->  
<include file="$(find nav_demo)/launch/nav04_amcl.launch" />  
<!-- 运行move_base节点 -->  
<include file="$(find nav_demo)/launch/nav05_path_dwa.launch" />  
<!-- 运行rviz -->  
<node pkg="rviz" type="rviz" name="rviz" args="-d $(find nav_demo)/config/single_nav.rviz" />  
</launch>  
```
#### （3）上位机与底盘的通信  
newt.py  
```python
#!/usr/bin/env python  
#coding=utf-8  
import serial  
import roslib; roslib.load_manifest('mbot_bringup')  
import rospy  
from geometry_msgs.msg import Twist, Quaternion, TransformStamped  
from math import sqrt, atan2, pow  
from threading import Thread  
from nav_msgs.msg import Odometry  
import time  
def callback(msg):  
cmd_twist_rotation = msg.angular.z  
cmd_twist_x = msg.linear.x  
cmd_twist_y = msg.linear.y  
th_1 = cmd_twist_rotation * 1000  
x_1 = cmd_twist_x * 1000  
y_1 = cmd_twist_y * 1000  
if int(x_1) < 0:  
x_2 = int(x_1) & 0xffff  
x_2 = str(hex(x_2))  
else:  
x_2 = str(hex(int(x_1)))  
num_x_2 = len(x_2)  
if num_x_2 < 4:  
send_x_2 = (x_2[-1:])  
x_2 = '000' + send_x_2  
if num_x_2 == 4:  
send_x_2 = (x_2[-2:])  
x_2 = '00' + send_x_2  
if num_x_2 == 5:  
send_x_2 = (x_2[-3:])  
x_2 = '0' + send_x_2  
if num_x_2 == 6:  
send_x_2 = (x_2[-4:])  
x_2 = send_x_2  
x_2_1 = (x_2[:2])  
x_2_2 = (x_2[-2:])  
x_2_1 = x_2_1.decode('hex')  
x_2_2 = x_2_2.decode('hex')  
print (x_2_1,x_2_2)  
if int(y_1) < 0:  
y_2 = int(y_1) & 0xffff  
y_2 = str(hex(y_2))  
else:  
y_2 = str(hex(int(y_1)))  
num_y_2 = len(y_2)  
if num_y_2 < 4:  
send_y_2 = (y_2[-1:])  
y_2 = '000' + send_y_2  
if num_y_2 == 4:  
send_y_2 = (y_2[-2:])  
y_2 = '00' + send_y_2  
if num_y_2 == 5:  
send_y_2 = (y_2[-3:])  
y_2 = '0' + send_y_2  
if num_y_2 == 6:  
send_y_2 = (y_2[-4:])  
y_2 = send_y_2  
y_2_1 = (y_2[:2])  
y_2_2 = (y_2[-2:])  
y_2_1 = y_2_1.decode('hex')  
y_2_2 = y_2_2.decode('hex')  
print (y_2_1,y_2_2)  
if int(th_1) < 0:  
th_2 = int(th_1) & 0xffff  
th_2 = str(hex(th_2))  
else:  
th_2 = str(hex(int(th_1)))  
num_th_2 = len(th_2)  
if num_th_2 < 4:  
send_th_2 = (th_2[-1:])  
th_2 = '000' + send_th_2  
if num_th_2 == 4:  
send_th_2 = (th_2[-2:])  
th_2 = '00' + send_th_2  
if num_th_2 == 5:  
send_th_2 = (th_2[-3:])  
th_2 = '0' + send_th_2  
if num_th_2 == 6:  
send_th_2 = (th_2[-4:])  
th_2 = send_th_2  
th_2_1 = (th_2[:2])  
th_2_2 = (th_2[-2:])  
th_2_1 = th_2_1.decode('hex')  
th_2_2 = th_2_2.decode('hex')  
print (th_2_1,th_2_2)  
ser.write(b'\xAA')  
time.sleep(0.0004)  
ser.write(b'\xBB')  
time.sleep(0.0004)  
ser.write(b'\x0A')  
time.sleep(0.0004)  
ser.write(b'\x12')  
time.sleep(0.0004)  
ser.write(b'\x02')  
time.sleep(0.0004)  
ser.write(x_2_2)  
time.sleep(0.0004)  
ser.write(x_2_1)  
time.sleep(0.0004)  
ser.write(y_2_2)  
time.sleep(0.0004)  
ser.write(y_2_1)  
time.sleep(0.0004)  
ser.write(th_2_2)  
time.sleep(0.0004)  
ser.write(th_2_1)  
time.sleep(0.0004)  
ser.write(b'\x00')  
time.sleep(0.0004)  
def listener():  
rospy.init_node('cmd_vel_listener')  
rospy.Subscriber("/cmd_vel", Twist, callback)  
# rospy.Rate(10)  
rospy.spin()  
if __name__ == '__main__':  
print('serial')  
ser = serial.Serial("/dev/carserial",115200,timeout = 5)  
if ser.is_open:  
print('open_success')  
ser.write(b'\x11')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
ser.write(b'\x00')  
time.sleep(0.001)  
print('init_success')  
listener()  
```
#### （4）执行  
实现上位机与底盘的通信，进入以下路径newznzc_ws/src/car_bringup/scripts，运行newt.py打开终端输入：  
`python newt.py  `
启动定位导航，在nav_demo打开launch文件，打开终端输入：  
`roslaunch nav_c.launch  `
导航的实现  
拖动2D Pose Estimate选择一个方向，使动态激光点云尽可能与构建的地图边缘重合；接着拖动2D Nav Goal选择一个方向实现自主导航。  

## 5.5实验总结  
通过本次实验，学生可以掌握移动机器人定位与路径规划方法，掌握ROS中ACML节点的使用方法，掌握navigation软件包的使用方法。  

## 5.6实验参考结果  
仿真环境下机器人路径规划结果如下图所示：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251608719-03b2d91d-57bc-4bcd-b657-1390e3a00fe2.png?x-oss-process=image%2Fformat%2Cwebp)

  
MOWEN机器人实物定位与路径规划结果如下图所示：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251609043-8231d838-34fb-4b63-aa82-fd447480bb8f.png?x-oss-process=image%2Fformat%2Cwebp)

  

## 5.7相关的测试代码  
仿真部分，见代码包4_lidar_navigation/src/nav_demo;  
实车部分，见代码包newznzc_ws/src/nav_demo  
  
  
