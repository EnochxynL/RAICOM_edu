# 实验三 基于Gazebo的机器人仿真  

## 3.1实验目的  
掌握URDF文件的编程；  
掌握Gazebo软件的使用。  

## 3.2实验设备  
雷达模块一台；  
无线键鼠一套；  
显示器一套。  

## 3.3实验原理  
本节主要介绍URDF和Gazebo的基本集成流程；要在Gazebo中显示机器人，URDF需要进行额外的配置；以及关于Gazebo仿真环境的搭建。  

### 3.3.1 URDF与Gazebo基本集成流程  
#### （1）创建功能包，导入依赖项；  
创建新功能包，导入依赖包：urdf、xacro、gazebo_ros、gazebo_ros_control、gazebo_plugins。  
#### （2）编写URDF或者Xacro文件；  
创建一个机器人模型（盒状即可），显示在Gazebo中：  
```xml
<robot name="mycar">  
<link name="base_link">  
  
<visual>  
<geometry>  
<box size="0.5 0.3 0.1" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
<material name="yellow">  
<color rgba="0.5 0.3 0.0 1" />  
</material>  
</visual>  
  
<collision>  
<geometry>  
<box size="0.5 0.3 0.1" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
</collision>  
  
<inertial>  
<origin xyz="0 0 0" />  
<mass value="2" />  
<inertia ixx="1" ixy="0" ixz="0" iyy="0" iyz="1" izz="1" />  
</inertial>  
</link>  
  
<gazebo reference="base_link">  
<material>Gazebo/Red</material>  
</gazebo>  
  
</robot>  
```
注意：当URDF需要与Gazebo集成时，和Rviz有明显区别：  
a.必须使用collision标签，因为既然是仿真环境，那么必然涉及到碰撞检测，collision提供碰撞检测的依据。  
b.必须使用inertial标签，此标签标注了当前机器人某个刚体部分的惯性矩阵，用于一些力学相关的仿真计算。  
c.颜色设置，也需要重新使用gazebo标签标注，因为之前的颜色设置为了方便调试包含透明度，仿真环境下没有此选项。  
#### （3）启动Gazebo并显示机器人模型  
launch文件实现：  
```xml
<launch>  
  
<!-- 将 Urdf 文件的内容加载到参数服务器 -->  
<param name="robot_description" textfile="$(find test_03)/urdf/car.urdf" />  
  
<!-- 启动 gazebo 仿真环境，当前环境为空环境 -->  
<include file="$(find gazebo_ros)/launch/empty_world.launch" />  
  
<!-- 在 gazebo 中显示机器人模型 -->  
<node pkg="gazebo_ros" type="spawn_model" name="model" args="-urdf -model mycar -param robot_description" />  
<!--  
在 Gazebo 中加载一个机器人模型，该功能由 gazebo_ros 下的 spawn_model 提供:  
-urdf 加载的是 urdf 文件  
-model mycar 模型名称是 mycar  
-param robot_description 从参数 robot_description 中载入模型  
-x 模型载入的 x 坐标  
-y 模型载入的 y 坐标  
-z 模型载入的 z 坐标  
-->  
  
</launch>  
```
## 3.4实验步骤和内容  

### 3.4.1 URDF集成Gazebo相关设置  
Gazebo在集成URDF时，需要做一些修改。比如：必须添加collision碰撞属性相关参数；必须添加inertial惯性矩阵相关参数；除此之外，如果移植Rviz中机器人的颜色设置是没有显示的，颜色设置也必须要做出相应的变更。  
#### （1）collision  
如果机器人link是标准的几何体形状，和link的visual属性设置一致即可。  
#### （2）inertial  
惯性矩阵的设置需要结合link的质量与外形参数动态生成，标准的球体、圆柱与立方体的惯性矩阵公式如下（已经封装为xacro实现）。  
1）球体惯性矩阵：  
```xml
<!-- Macro for inertia matrix -->  
<xacro:macro name="sphere_inertial_matrix" params="m r">  
<inertial>  
<mass value="${m}" />  
<inertia ixx="${2*m*r*r/5}" ixy="0" ixz="0"  
iyy="${2*m*r*r/5}" iyz="0"  
izz="${2*m*r*r/5}" />  
</inertial>  
</xacro:macro>  
```
2）圆柱惯性矩阵：  
```xml
<xacro:macro name="cylinder_inertial_matrix" params="m r h">  
<inertial>  
<mass value="${m}" />  
<inertia ixx="${m*(3*r*r+h*h)/12}" ixy = "0" ixz = "0"  
iyy="${m*(3*r*r+h*h)/12}" iyz = "0"  
izz="${m*r*r/2}" />  
</inertial>  
</xacro:macro>  
```
3）立方体惯性矩阵：  
```xml
<xacro:macro name="Box_inertial_matrix" params="m l w h">  
<inertial>  
<mass value="${m}" />  
<inertia ixx="${m*(h*h + l*l)/12}" ixy = "0" ixz = "0"  
iyy="${m*(w*w + l*l)/12}" iyz= "0"  
izz="${m*(w*w + h*h)/12}" />  
</inertial>  
</xacro:macro>  
```
需要注意的是，原则上，除了base_footprint外，机器人的每个刚体部分都需要设置惯性矩阵，且惯性矩阵必须经计算得出，如果随意定义刚体部分的惯性矩阵，那么可能会导致机器人在Gazebo中出现抖动，移动等现象。  
#### （3）颜色设置  
在gazebo中显示link的颜色，必须要使用指定的标签：  
<gazebo reference="link节点名称">  
<material>Gazebo/Blue</material>  
</gazebo>  
注意：material标签中，设置的值区分大小写，颜色可以设置为Red Blue Green Black ...  

### 3.4.2 Gazebo仿真环境搭建  
Gazebo中创建仿真实现方式有两种：  
方式1：直接添加内置组件创建仿真环境  
方式2：手动绘制仿真环境（更为灵活）  
也还可以直接下载使用官方或第三方提高的仿真环境插件。  
#### （1）添加内置组件创建仿真环境  
1）启动Gazebo并添加组件  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251606218-2ab145f7-ed7c-4cd1-97fe-f00167f51bc6.png?x-oss-process=image%2Fformat%2Cwebp)

  
2）保存仿真环境  
添加完毕后，选择file ---> Save World as选择保存路径（功能包下：worlds目录），文件名自定义，后缀名设置为.world。  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251606466-195307ca-935e-451b-be07-2eb118a1c866.png?x-oss-process=image%2Fformat%2Cwebp)

  
3）启动  
```xml
<launch>  
  
<!-- 将 Urdf 文件的内容加载到参数服务器 -->  
<param name="robot_description" command="$(find xacro)/xacro $(find test_03)/xacro/mycar.xacro" />  
  
<!-- 启动 gazebo 仿真环境 -->  
<include file="$(find gazebo_ros)/launch/empty_world.launch">  
<arg name="world_name" value="$(find test_03)/worlds/box_house.world" />  
</include>  
  
<!-- 在 gazebo 中显示机器人模型 -->  
<node pkg="gazebo_ros" type="spawn_model" name="model" args="-urdf -model mycar -param robot_description" />  
  
</launch>  
```
#### （2）自定义仿真环境  
1）启动gazebo打开构建面板，绘制仿真环境  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251606811-aeb5aae7-2c91-46d0-9ee8-d9358687b00e.png?x-oss-process=image%2Fformat%2Cwebp)

  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251607050-9494af82-c067-4c58-8a7b-0f16c3f2eae5.png?x-oss-process=image%2Fformat%2Cwebp)

  
2）保存构建的环境  
点击：左上角file ---> Save（保存路径功能包下的：models）  
然后file ---> Exit Building Editor  
3）保存为world文件  
可以像方式1一样再添加一些插件，然后保存为world文件（保存路径功能包下的：worlds）。  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251607364-902f825f-7900-4698-ab39-4136cb21a0cc.png?x-oss-process=image%2Fformat%2Cwebp)

  
4）启动  
同方式1。  
#### （2）使用官方提供的插件  
当前Gazebo提供的仿真道具有限，还可以下载官方支持，可以提供更为丰富的仿真实现，具体实现如下：  
1）下载官方模型库  
$ git clone [https://github.com/osrf/gazebo_models](https://github.com/osrf/gazebo_models)  
注意：此过程可能比较耗时。  
2）将模型库复制进gazebo  
将得到的gazebo_models文件夹内容复制到/usr/share/gazebo-*/models  
3）应用  
重启Gazebo，选择左侧菜单栏的insert可以选择并插入相关道具了  

## 3.5实验总结  
通过本次实，学生可以掌握URDF文件的编程与Gazebo软件的使用。  

## 3.6实验参考结果  
将之前的机器人模型（xacro版）显示在gazebo中  

### 3.6.1编写封装惯性矩阵算法的xacro文件  
```xml
<robot name="base" xmlns:xacro="http://wiki.ros.org/xacro">  
  
<xacro:macro name="sphere_inertial_matrix" params="m r">  
<inertial>  
<mass value="${m}" />  
<inertia ixx="${2*m*r*r/5}" ixy="0" ixz="0"  
iyy="${2*m*r*r/5}" iyz="0"  
izz="${2*m*r*r/5}" />  
</inertial>  
</xacro:macro>  
  
<xacro:macro name="cylinder_inertial_matrix" params="m r h">  
<inertial>  
<mass value="${m}" />  
<inertia ixx="${m*(3*r*r+h*h)/12}" ixy = "0" ixz = "0"  
iyy="${m*(3*r*r+h*h)/12}" iyz = "0"  
izz="${m*r*r/2}" />  
</inertial>  
</xacro:macro>  
  
<xacro:macro name="Box_inertial_matrix" params="m l w h">  
<inertial>  
<mass value="${m}" />  
<inertia ixx="${m*(h*h + l*l)/12}" ixy = "0" ixz = "0"  
iyy="${m*(w*w + l*l)/12}" iyz= "0"  
izz="${m*(w*w + h*h)/12}" />  
</inertial>  
</xacro:macro>  
</robot> 
``` 

### 3.6.2复制相关xacro文件，并设置collision,inertial和color等参数  
#### （1）底盘Xacro文件  
```xml
<robot name="car_base" xmlns:xacro="http://www.ros.org/wiki/xacro">  
  
<xacro:property name="PI" value="3.1415927"/>  
  
<material name="black">  
<color rgba="0.0 0.0 0.0 1.0" />  
</material>  
  
<xacro:property name="base_footprint_radius" value="0.001" />  
<xacro:property name="base_link_radius" value="0.1" />  
<xacro:property name="base_link_length" value="0.08" />  
<xacro:property name="earth_space" value="0.015" />  
<xacro:property name="base_link_m" value="0.5" />  
  
<link name="base_footprint">  
<visual>  
<geometry>  
<sphere radius="${base_footprint_radius}" />  
</geometry>  
</visual>  
</link>  
  
<link name="base_link">  
<visual>  
<geometry>  
<cylinder radius="${base_link_radius}" length="${base_link_length}" />  
</geometry>  
<origin xyz="0 0 0" rpy="0 0 0" />  
<material name="yellow">  
<color rgba="0.8 0.3 0.1 1.0" />  
</material>  
</visual>  
<collision>  
<geometry>  
<cylinder radius="${base_link_radius}" length="${base_link_length}" />  
</geometry>  
<origin xyz="0 0 0" rpy="0 0 0" />  
</collision>  
<xacro:cylinder_inertial_matrix m="${base_link_m}" r="${base_link_radius}" h="${base_link_length}" />  
</link>  
  
<gazebo reference="base_link">  
<material>Gazebo/Orange</material>  
</gazebo>  
  
<joint name="base_link_to_base_footprint" type="fixed">  
<parent link="base_footprint" />  
<child link="base_link" />  
<origin xyz="0 0 ${earth_space + base_link_length / 2 }" />  
</joint>  
  
<xacro:property name="wheel_radius" value="0.0325" />  
<xacro:property name="wheel_length" value="0.015" />  
<xacro:property name="wheel_m" value="0.05" />  
  
<xacro:macro name="add_wheels" params="name flag">  
<link name="${name}_wheel">  
<visual>  
<geometry>  
<cylinder radius="${wheel_radius}" length="${wheel_length}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="${PI / 2} 0.0 0.0" />  
<material name="black" />  
</visual>  
<collision>  
<geometry>  
<cylinder radius="${wheel_radius}" length="${wheel_length}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="${PI / 2} 0.0 0.0" />  
</collision>  
<xacro:cylinder_inertial_matrix m="${wheel_m}" r="${wheel_radius}" h="${wheel_length}" />  
</link>  
  
<gazebo reference="${name}_wheel">  
<material>Gazebo/Red</material>  
</gazebo>  
  
<joint name="${name}_wheel_to_base_link" type="continuous">  
<parent link="base_link" />  
<child link="${name}_wheel" />  
<origin xyz="0 ${flag * base_link_radius} ${-(earth_space + base_link_length / 2 - wheel_radius) }" />  
<axis xyz="0 1 0" />  
</joint>  
</xacro:macro>  
<xacro:add_wheels name="left" flag="1" />  
<xacro:add_wheels name="right" flag="-1" />  
  
<xacro:property name="support_wheel_radius" value="0.0075" />  
<xacro:property name="support_wheel_m" value="0.03" />  
  
<xacro:macro name="add_support_wheel" params="name flag" >  
<link name="${name}_wheel">  
<visual>  
<geometry>  
<sphere radius="${support_wheel_radius}" />  
</geometry>  
<origin xyz="0 0 0" rpy="0 0 0" />  
<material name="black" />  
</visual>  
<collision>  
<geometry>  
<sphere radius="${support_wheel_radius}" />  
</geometry>  
<origin xyz="0 0 0" rpy="0 0 0" />  
</collision>  
<xacro:sphere_inertial_matrix m="${support_wheel_m}" r="${support_wheel_radius}" />  
</link>  
  
<gazebo reference="${name}_wheel">  
<material>Gazebo/Red</material>  
</gazebo>  
  
<joint name="${name}_wheel_to_base_link" type="continuous">  
<parent link="base_link" />  
<child link="${name}_wheel" />  
<origin xyz="${flag * (base_link_radius - support_wheel_radius)} 0 ${-(base_link_length / 2 + earth_space / 2)}" />  
<axis xyz="1 1 1" />  
</joint>  
</xacro:macro>  
  
<xacro:add_support_wheel name="front" flag="1" />  
<xacro:add_support_wheel name="back" flag="-1" />  
  
</robot>  
```
注意：如果机器人模型在Gazebo中产生了抖动，滑动，缓慢位移...诸如此类情况，请查看：  
●惯性矩阵是否设置了，且设置是否正确合理；  
●车轮翻转需要依赖于PI值，如果PI值精度偏低，也可能导致上述情况产生。  
#### （2）摄像头Xacro文件  
```xml
<robot name="my_camera" xmlns:xacro="http://wiki.ros.org/xacro">  
  
<xacro:property name="camera_length" value="0.01" />  
<xacro:property name="camera_width" value="0.025" />  
<xacro:property name="camera_height" value="0.025" />  
<xacro:property name="camera_x" value="0.08" />  
<xacro:property name="camera_y" value="0.0" />  
<xacro:property name="camera_z" value="${base_link_length / 2 + camera_height / 2}" />  
<xacro:property name="camera_m" value="0.01" />  
  
<link name="camera">  
<visual>  
<geometry>  
<box size="${camera_length} ${camera_width} ${camera_height}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
<material name="black" />  
</visual>  
<collision>  
<geometry>  
<box size="${camera_length} ${camera_width} ${camera_height}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
</collision>  
<xacro:Box_inertial_matrix m="${camera_m}" l="${camera_length}" w="${camera_width}" h="${camera_height}" />  
</link>  
  
<gazebo reference="camera">  
<material>Gazebo/Blue</material>  
</gazebo>  
  
<joint name="camera_to_base_link" type="fixed">  
<parent link="base_link" />  
<child link="camera" />  
<origin xyz="${camera_x} ${camera_y} ${camera_z}" />  
</joint>  
  
</robot>  
```
#### （3）雷达Xacro文件  
```xml
<robot name="my_laser" xmlns:xacro="http://wiki.ros.org/xacro">  
  
<xacro:property name="support_length" value="0.15" />  
<xacro:property name="support_radius" value="0.01" />  
<xacro:property name="support_x" value="0.0" />  
<xacro:property name="support_y" value="0.0" />  
<xacro:property name="support_z" value="${base_link_length / 2 + support_length / 2}" />  
<xacro:property name="support_m" value="0.02" />  
  
<link name="support">  
<visual>  
<geometry>  
<cylinder radius="${support_radius}" length="${support_length}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
<material name="red">  
<color rgba="0.8 0.2 0.0 0.8" />  
</material>  
</visual>  
<collision>  
<geometry>  
<cylinder radius="${support_radius}" length="${support_length}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
</collision>  
<xacro:cylinder_inertial_matrix m="${support_m}" r="${support_radius}" h="${support_length}" />  
</link>  
  
<gazebo reference="support">  
<material>Gazebo/White</material>  
</gazebo>  
  
<joint name="support_to_base_link" type="fixed">  
<parent link="base_link" />  
<child link="support" />  
<origin xyz="${support_x} ${support_y} ${support_z}" />  
</joint>  
  
<xacro:property name="laser_length" value="0.05" />  
<xacro:property name="laser_radius" value="0.03" />  
<xacro:property name="laser_x" value="0.0" />  
<xacro:property name="laser_y" value="0.0" />  
<xacro:property name="laser_z" value="${support_length / 2 + laser_length / 2}" />  
<xacro:property name="laser_m" value="0.1" />  
  
<link name="laser">  
<visual>  
<geometry>  
<cylinder radius="${laser_radius}" length="${laser_length}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
<material name="black" />  
</visual>  
<collision>  
<geometry>  
<cylinder radius="${laser_radius}" length="${laser_length}" />  
</geometry>  
<origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0" />  
</collision>  
<xacro:cylinder_inertial_matrix m="${laser_m}" r="${laser_radius}" h="${laser_length}" />  
</link>  
  
<gazebo reference="laser">  
<material>Gazebo/Black</material>  
</gazebo>  
<joint name="laser_to_support" type="fixed">  
<parent link="support" />  
<child link="laser" />  
<origin xyz="${laser_x} ${laser_y} ${laser_z}" />  
</joint>  
</robot>  
```
#### （4）组合底盘、摄像头与雷达的Xacro文件  
```xml
<robot name="mycar" xmlns:xacro="http://wiki.ros.org/xacro">  
  
<xacro:include filename="head.xacro" />  
<xacro:include filename="demo05_car_base.urdf.xacro" />  
<xacro:include filename="demo06_car_camera.urdf.xacro" />  
<xacro:include filename="demo07_car_laser.urdf.xacro" />  
  
</robot>  
```

### 3.6.3在launch文件中启动gazebo并添加机器人模型  
```xml
<launch>  
  
<!-- 将 Urdf 文件的内容加载到参数服务器 -->  
<param name="robot_description" command="$(find xacro)/xacro $(find test_03)/xacro/mycar.xacro" />  
  
<!-- 启动 gazebo 仿真环境 -->  
<include file="$(find gazebo_ros)/launch/empty_world.launch" />  
  
<!-- 在 gazebo 中显示机器人模型 -->  
<node pkg="gazebo_ros" type="spawn_model" name="model" args="-urdf -model mycar -param robot_description" />  
  
</launch>  
```
结果演示如下图：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251607611-0ede93a0-adf1-4e0e-9604-a9c4b6c5db11.png?x-oss-process=image%2Fformat%2Cwebp)

  
  
  
  
