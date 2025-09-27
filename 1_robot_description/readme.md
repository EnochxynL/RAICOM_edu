
# 实验二 ROS的机器人建模  

## 2.1实验目的  
掌握URDF文件格式及基本概念；  
掌握ROS机器人建模方法。  

## 2.2实验设备  
雷达模块一台；  
无线键鼠一套；  
显示器一套。  

## 2.3实验原理  
URDF是Unified Robot Description Format的首字母缩写，直译为统一（标准化）机器人描述格式，可以以一种XML的方式描述机器人的部分结构，比如底盘、摄像头、激光雷达、机械臂以及不同关节的自由度,该文件可以被C++内置的解释器转换成可视化的机器人模型，是ROS中实现机器人仿真的重要组件。  
URDF文件是一个标准的XML文件，在ROS中预定义了一系列的标签用于描述机器人模型，机器人模型可能较为复杂，但是ROS的URDF中机器人的组成却是较为简单，可以主要简化为两部分：连杆（link标签）与 关节（joint标签）：  
●robot 根标签，类似于launch文件中的launch标签  
●link 连杆标签  
●joint 关节标签  
●gazebo 集成gazebo需要使用的标签  
关于gazebo标签，后期在使用gazebo仿真时，才需要使用到，用于配置仿真环境所需参数，比如：机器人材料属性、gazebo插件等，但是该标签不是机器人模型必须的，只有在仿真时才需设置。  
另请参考：[https://wiki.ros.org/urdf/XML](https://wiki.ros.org/urdf/XML)  

## 2.4实验步骤和内容  

### 2.4.1 UDRF的建模实现  
需求描述：  
创建一个四轮圆柱状机器人模型，机器人参数如下，底盘为圆柱状，半径10cm，高8cm，四轮由两个驱动轮和两个万向支撑轮组成，两个驱动轮半径为3.25cm，轮胎宽度1.5cm，两个万向轮为球状，半径0.75cm，底盘离地间距为1.5cm（与万向轮直径一致）。  
实现流程：  
创建机器人模型可以分步骤实现：  
#### （1）新建urdf以及launch文件  
urdf文件：基本实现  
```xml
<robot name="mycar">  
<!-- 设置 base_footprint -->  
<link name="base_footprint">  
<visual>  
<geometry>  
<sphere radius="0.001" />  
</geometry>  
</visual>  
</link>  
  
<!-- 添加底盘 -->  
  
  
<!-- 添加驱动轮 -->  
  
  
<!-- 添加万向轮(支撑轮) -->  
</robot>  
```
launch文件：  
```xml
<launch>  
<!-- 将 urdf 文件内容设置进参数服务器 -->  
<param name="robot_description" textfile="$(find test_02)/urdf/robot.urdf" />  
  
<!-- 启动 rivz -->  
<node pkg="rviz" type="rviz" name="rviz" args="-d $(find test_02)/config/robot.rviz" />  
  
<!-- 启动机器人状态和关节状态发布节点 -->  
<node pkg="robot_state_publisher" type="robot_state_publisher" name="robot_state_publisher" />  
<node pkg="joint_state_publisher" type="joint_state_publisher" name="joint_state_publisher" />  
  
<!-- 启动图形化的控制关节运动节点 -->  
<node pkg="joint_state_publisher_gui" type="joint_state_publisher_gui" name="joint_state_publisher_gui" />  
</launch>  
```
#### （2）底盘搭建  
```xml
<link name="base_link">  
<visual>  
<geometry>  
<cylinder radius="0.1" length="0.08" />  
</geometry>  
<origin xyz="0 0 0" rpy="0 0 0" />  
<material name="yellow">  
<color rgba="0.8 0.3 0.1 1.0" />  
</material>  
</visual>  
</link>  
  
<joint name="base_link_to_base_footprint" type="fixed">  
<parent link="base_footprint" />  
<child link="base_link"/>  
<origin xyz="0 0 0.055" />  
</joint>  
```
#### （3）添加驱动轮  
```xml
<link name="left_wheel">  
<visual>  
<geometry>  
<cylinder radius="0.0325" length="0.015" />  
</geometry>  
<origin xyz="0 0 0" rpy="1.57 0 0" />  
<material name="black">  
<color rgba="0.0 0.0 0.0 1.0" />  
</material>  
</visual>  
  
</link>  
  
<joint name="left_wheel_to_base_link" type="continuous">  
<parent link="base_link" />  
<child link="left_wheel" />  
<origin xyz="0 0.1 -0.0225" />  
<axis xyz="0 1 0" />  
</joint>  
  
  
<link name="right_wheel">  
<visual>  
<geometry>  
<cylinder radius="0.0325" length="0.015" />  
</geometry>  
<origin xyz="0 0 0" rpy="1.57 0 0" />  
<material name="black">  
<color rgba="0.0 0.0 0.0 1.0" />  
</material>  
</visual>  
  
</link>  
  
<joint name="right_wheel_to_base_link" type="continuous">  
<parent link="base_link" />  
<child link="right_wheel" />  
<origin xyz="0 -0.1 -0.0225" />  
<axis xyz="0 1 0" />  
</joint>  
```
#### （4）添加万向轮  
```xml
<link name="front_wheel">  
<visual>  
<geometry>  
<sphere radius="0.0075" />  
</geometry>  
<origin xyz="0 0 0" rpy="0 0 0" />  
<material name="black">  
<color rgba="0.0 0.0 0.0 1.0" />  
</material>  
</visual>  
</link>  
<joint name="front_wheel_to_base_link" type="continuous">  
<parent link="base_link" />  
<child link="front_wheel" />  
<origin xyz="0.0925 0 -0.0475" />  
<axis xyz="1 1 1" />  
</joint>  
  
<link name="back_wheel">  
<visual>  
<geometry>  
<sphere radius="0.0075" />  
</geometry>  
<origin xyz="0 0 0" rpy="0 0 0" />  
<material name="black">  
<color rgba="0.0 0.0 0.0 1.0" />  
</material>  
</visual>  
</link>  
<joint name="back_wheel_to_base_link" type="continuous">  
<parent link="base_link" />  
<child link="back_wheel" />  
<origin xyz="-0.0925 0 -0.0475" />  
<axis xyz="1 1 1" />  
</joint>  
```

### 2.4.2 URDF优化Xacro  
需求描述：  
使用xacro优化上一节案例中驱动轮实现，需要使用变量封装底盘的半径、高度，使用数学公式动态计算底盘的关节点坐标，使用Xacro宏封装轮子重复的代码并调用宏创建两个轮子（注意：在此，演示Xacro的基本使用，不必要生成合法的URDF）。  
实现流程：  
利用xacro优化上述机器人模型可以分步骤实现：  
#### （1）Xacro文件编写  
编写Xacro文件，以变量的方式封装属性（常量半径、高度、车轮半径...），以函数的方式封装重复实现（车轮的添加）。  
```xml
<robot name="mycar" xmlns:xacro="http://wiki.ros.org/xacro">  
<!-- 属性封装 -->  
<xacro:property name="wheel_radius" value="0.0325" />  
<xacro:property name="wheel_length" value="0.0015" />  
<xacro:property name="PI" value="3.1415927" />  
<xacro:property name="base_link_length" value="0.08" />  
<xacro:property name="lidi_space" value="0.015" />  
<!-- 宏 -->  
<xacro:macro name="wheel_func" params="wheel_name flag" >  
<link name="${wheel_name}_wheel">  
<visual>  
<geometry>  
<cylinder radius="${wheel_radius}" length="${wheel_length}" />  
</geometry>  
  
<origin xyz="0 0 0" rpy="${PI / 2} 0 0" />  
  
<material name="wheel_color">  
<color rgba="0 0 0 0.3" />  
</material>  
</visual>  
</link>  
  
<joint name="${wheel_name}_to_link" type="continuous">  
<parent link="base_link" />  
<child link="${wheel_name}_wheel" />  
<!--  
x 无偏移  
y 车体半径  
z z= 车体高度 / 2 + 离地间距 - 车轮半径  
-->  
<origin xyz="0 ${0.1 * flag} ${(base_link_length / 2 + lidi_space - wheel_radius) * -1}" rpy="0 0 0" />  
<axis xyz="0 1 0" />  
</joint>  
</xacro:macro>  
<!-- 调用语法 -->  
<xacro:wheel_func wheel_name="left" flag="1" />  
<xacro:wheel_func wheel_name="right" flag="-1" />  
</robot>  
```
#### （2）Xacro文件转换成urdf文件  
命令行进入xacro文件所属目录，执行：rosrun xacro xacro xxx.xacro > xxx.urdf，会将xacro文件解析为urdf文件，内容如下：  
```xml
<?xml version="1.0" encoding="utf-8"?>  
<!-- =================================================================================== -->  
<!-- | This document was autogenerated by xacro from demo01_helloworld.urdf.xacro | -->  
<!-- | EDITING THIS FILE BY HAND IS NOT RECOMMENDED | -->  
<!-- =================================================================================== -->  
<robot name="mycar">  
<link name="left_wheel">  
<visual>  
<geometry>  
<cylinder length="0.0015" radius="0.0325"/>  
</geometry>  
<origin rpy="1.57079635 0 0" xyz="0 0 0"/>  
<material name="wheel_color">  
<color rgba="0 0 0 0.3"/>  
</material>  
</visual>  
</link>  
<joint name="left_to_link" type="continuous">  
<parent link="base_link"/>  
<child link="left_wheel"/>  
<!--  
x 无偏移  
y 车体半径  
z z= 车体高度 / 2 + 离地间距 - 车轮半径  
-->  
<origin rpy="0 0 0" xyz="0 0.1 -0.0225"/>  
<axis xyz="0 1 0"/>  
</joint>  
<link name="right_wheel">  
<visual>  
<geometry>  
<cylinder length="0.0015" radius="0.0325"/>  
</geometry>  
<origin rpy="1.57079635 0 0" xyz="0 0 0"/>  
<material name="wheel_color">  
<color rgba="0 0 0 0.3"/>  
</material>  
</visual>  
</link>  
<joint name="right_to_link" type="continuous">  
<parent link="base_link"/>  
<child link="right_wheel"/>  
<!--  
x 无偏移  
y 车体半径  
z z= 车体高度 / 2 + 离地间距 - 车轮半径  
-->  
<origin rpy="0 0 0" xyz="0 -0.1 -0.0225"/>  
<axis xyz="0 1 0"/>  
</joint>  
</robot>  
```
注意：该案例编写生成的是非法的URDF文件，目的在于演示Xacro的极简使用以及优点。  

## 2.5实验总结  
通过本次实验，学生可以掌握URDF文件格式及基本概念与ROS机器人建模方法。  

## 2.6实验参考结果  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251605979-d1fe9dfb-902e-48cc-bb80-0bd0b6d26009.png?x-oss-process=image%2Fformat%2Cwebp)
