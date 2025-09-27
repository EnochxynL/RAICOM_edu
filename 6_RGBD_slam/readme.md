
# 实验七 基于RGB-D的移动机器人室内建图  

## 7.1实验目的  
掌握depthimage_to_laserscan软件包的使用；  
掌握基于RGB-D的移动机器人室内建图。  

## 7.2实验设备  
Dabai_dcw2相机一台；  
无线键鼠一套；  
显示器一套。  

## 7.3实验步骤和内容  
MOWEN机器人是四轮差速底盘，编码器的信息收集后转换成里程计信息会有比较大的误差，并且墨问机器人质量较重，在摩擦力较大的地面上，在旋转的过程中，里程计的信息会相当的不准。所以目前用的是激光里程计，底盘就只负责接收速度指令。  
本次实验采用的是MOWEN机器人上搭载的Astra相机作为视觉传感器，利用depthimage_to_laserscan功能包将深度相机的信息转为激光点数据来进行室内建图。激光里程计现在用的是laser_scan_matcher功能包，从网上下载这个功能包，打开里面的demo文件，找到demo_gmapping.launch，打开这个文件进行相关的参数修改就可以进行gmapping建图。与此同时运行键盘控制小车的程序，通过键盘使小车运动建图。  

## 7.4实验步骤和内容  
#### （1）安装depthimage_to_laserscan功能包  
安装depthimage_to_laserscan包（将深度图像信息转换成激光雷达信息），命令如下（机器人内部已经配置过）：  
```
sudo apt-get install ros-<ROS版本>-depthimage-to-laserscan  
```
#### （2）编写launch文件  
根据下载的laser_scan_matcher功能包，打开里面的demo文件，找到demo_gmapping.launch，打开这个文件进行相关的参数修改。  
Gmapping_depthimage2laserscan.launch文件  
```xml
<launch>  
<!-- 加载机器人模型-->  
<include file="$(find mowen)/launch/display.launch" />  
<!-- 启动rviz -->  
<!--node pkg="rviz" type="rviz" name="rviz"  
args="-d $(find laser_scan_matcher)/demo/demo_gmapping.rviz"/-->  
  
<!--启动深度相机信息转激光点数据节点-->  
<node pkg="depthimage_to_laserscan" type="depthimage_to_laserscan" name="depthimage_to_laserscan">  
<remap from="image" to="/camera/depth/image" />  
<param name="output_frame_id" value="camera_link" />  
</node>  
<!-- 启动laser_scan_matcher -->  
<node pkg="laser_scan_matcher" type="laser_scan_matcher_node"  
name="laser_scan_matcher_node">  
<param name="fixed_frame" value = "odom"/>  
<param name="max_iterations" value="10"/>  
<param name="base_frame" value="base_footprint"/>  
<param name="use_odom" value="false"/>  
<param name="publy_pose" value="true"/>  
<param name="publy_tf" value="true"/>  
</node>  
<!-- 启动gmapping -->  
<node pkg="gmapping" type="slam_gmapping" name="slam_gmapping">  
<param name="map_update_interval" value="0.05"/>  
<param name="maxUrange" value="10.0"/>  
<param name="sigma" value="0.05"/>  
<param name="kernelSize" value="1.0"/>  
<param name="lstep" value="0.05"/>  
<param name="astep" value="0.05"/>  
<param name="iterations" value="5.0"/>  
<param name="lsigma" value="0.075"/>  
<param name="ogain" value="3.0"/>  
<param name="lskip" value="0.0"/>  
<param name="minimumScore" value="0.0"/>  
<param name="srr" value="0.1"/>  
<param name="srt" value="0.2"/>  
<param name="str" value="0.1"/>  
<param name="stt" value="0.2"/>  
<param name="linearUpdate" value="0.5"/>  
<param name="angularUpdate" value="0.436"/>  
<param name="temporalUpdate" value="-1.0"/>  
<param name="resampleThreshold" value="0.5"/>  
<param name="particles" value="10.0"/>  
<param name="xmin" value="-1.0"/>  
<param name="ymin" value="-1.0"/>  
<param name="xmax" value="1.0"/>  
<param name="ymax" value="1.0"/>  
<param name="delta" value="0.05"/>  
<param name="llsamplerange" value="0.01"/>  
<param name="llsamplestep" value="0.01"/>  
<param name="lasamplerange" value="0.005"/>  
<param name="lasamplestep" value="0.005"/>  
</node>  
<node pkg="tf" type="static_transform_publisher" name="base_to_camera_link"  
args="0.1 0.0 0.25 0.0 0.0 0.0 /base_link /camera_link 40" />  
</launch>  
```
#### （3）执行  
1）启动相机  
进入`newznzc_ws/src/OrbbecSDK_ROS`路径，在此路径下打开终端输入：  
```
roslaunch dabai_dcw2.launch  
```
2）启动地图绘制的launch文件  
edu/6_RGBD_slam/src/laser_scan_matcher进入demo文件，在终端打开输入：  
```
roslaunch gmapping_depthimage2laserscan.launch  
```
3）启动rviz，另打开一个新的终端输入：  
```
rviz  
```
4）在rviz界面中添加：  
Map，将其Topic设置为/map；TF；RobotModel；LaserScan，将其Topic设置为/scan。  
5）用遥控器控制小车移动实现室内全局地图构建  
6）找到laser_scan_matcher进入demo文件，在终端打开输入：  
```
roslaunch nav02_map_save.launch  
```

## 7.5实验总结  
通过本次实验，学生可以掌握depthimage_to_laserscan软件包的使用，掌握基于RGB-D的移动机器人室内建图。  

## 7.6实验参考结果  
MOWEN机器人实物建图结果如下图所示：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251609904-135f14e6-b611-4ba9-9e4a-050b3ada7641.png?x-oss-process=image%2Fformat%2Cwebp)

  

## 7.7相关的测试代码  
相关代码见工作空间6_RGBD_slam  
