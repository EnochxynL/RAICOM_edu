---
share: false
---
# 2024-09-13桌面机器人实验指导书（ROS端）

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251603730-18fa4238-9cde-4472-b12b-419d87bccf13.png?x-oss-process=image%2Fformat%2Cwebp)

实验指导书  
  
  
国产化桌面级智能小车  
实验指导书-ROS端  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251604135-fa1be8df-c1e7-475f-8761-8feb5697af3d.png?x-oss-process=image%2Fformat%2Cwebp)

  
  
# 版权声明  
本文档的版权所有归属南京墨问科技有限公司。非经本公司书面许可，任何单位和个人不得擅自摘抄、复制本文档内容的部分或全部，并不得以任何形式传播。  
否则，由此引起的一切纠纷及损失损失与本公司无关，且本公司有权通过法律途径维护自身合法权益。  
## 免责声明
本产品不适合未满【 16 】周岁及其他不具备完全民事行为能力的人士使用，请避免上述人士接触本产品，在有上述人士出现的场合操作时请使用者格外注意。  
一旦开始使用本产品，即视为使用者已阅读、理解、认可和接受本产品的的全部条款和内容。使用者承诺对自已的行为及因此而产生的所有后果负责。使用者承诺仅出于正当目的使用本产品，并且同意本手册内容及南京墨问科技有限公司（以下简称“墨问科技”）可能针对本产品制定或更新的任何相关政策或者准则。  
在法律允许的最大范围内，本手册所描述的产品（含其硬件、软件、固件等）均“按照现状”提供，可能存在瑕疵、错误或故障，墨问科技不提供任何形式的明示或默示保证，包括但不限于适销性、安全性、质量满意度、适合特定目的、不侵犯第三方权利等保证；亦不对使用本手册或使用本公司产品导致的任何特殊、附带、偶然或间接的损害进行赔偿。  
使用本产品时，请远离机场、铁路、高速公路、高层建筑、电线等危险环境。  
请勿在下雨、雷电、沙尘、雾气、下雪、大风、低温等恶劣环境使用本产品。  
本产品为非防水设计，请勿尝试在靠近水源的地方使用。  
请勿在儿童嬉戏的场所附近操作本产品。  
请勿使用本产品追逐交通工具或影响交通工具的正常运行。  
请在每次使用前对本产品进行检查，包括但不限于零部件的牢固度、机体的裂痕和磨损、电池电量、指示灯的有效性等。当发现异常时，请立即停止使用并更换相应配件。  
工作状态异常的模组可能会发生意外，切勿启动或使用。  
墨问科技建议您在专业人员的指导下使用本手册。  
该手册所包含的所有安全方面的信息都不得视为墨问科技对本产品的安全性作出的任何形式的承诺及保证，即便遵循本手册及相关说明，使用过程中造成的危害或损失依然有可能发生，请使用者务必谨慎，严格按要求操作。 本产品的使用者有责任确保遵循相关国家的切实可行的法律法规，确保在本机器人的使用中不存在任何重大危险。使用者使用本产品直接或间接发生的任何违反法律规定的行为，墨问科技将不承担任何责任。  
# 目录 
[实验一.ROS系统的安装 1](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137212)  
[1.1实验目的 1](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137213)  
[1.2实验设备 1](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137214)  
[1.3实验原理 1](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137215)  
[1.3.1什么是Ubuntu？ 1](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137216)  
[1.3.2 ROS是什么？ 1](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137217)  
[1.3.3 什么是虚拟机软件VMware Workstation？ 2](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137218)  
[1.4实验步骤和内容 2](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137219)  
[1.4.1 安装过程 2](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137220)  
[1.5实验总结 7](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137221)  
[1.6实验参考结果 7](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137222)  
[实验二 ROS的机器人建模 8](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137223)  
[2.1实验目的 8](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137224)  
[2.2实验设备 8](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137225)  
[2.3实验原理 8](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137226)  
[2.4实验步骤和内容 8](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137227)  
[2.4.1 UDRF的建模实现 8](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137228)  
[2.4.2 URDF优化Xacro 13](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137229)  
[2.5实验总结 17](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137230)  
[2.6实验参考结果 18](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137231)  
[实验三 基于Gazebo的机器人仿真 19](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137232)  
[3.1实验目的 19](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137233)  
[3.2实验设备 19](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137234)  
[3.3实验原理 19](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137235)  
[3.3.1 URDF与Gazebo基本集成流程 19](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137236)  
[3.4实验步骤和内容 21](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137237)  
[3.4.1 URDF集成Gazebo相关设置 21](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137238)  
[3.4.2 Gazebo仿真环境搭建 23](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137239)  
[3.5实验总结 26](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137240)  
[3.6实验参考结果 26](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137241)  
[3.6.1编写封装惯性矩阵算法的xacro文件 26](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137242)  
[3.6.2复制相关xacro文件，并设置collision,inertial和color等参数 27](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137243)  
[3.6.3在launch文件中启动gazebo并添加机器人模型 36](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137244)  
[实验四 基于激光雷达的室内建图 38](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137245)  
[4.1实验目的 38](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137246)  
[4.2实验设备 38](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137247)  
[4.3实验原理 38](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137248)  
[4.3.1 SLAM (Simultaneous Localization and Mapping) 38](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137249)  
[4.3.2粒子滤波器 (Particle Filter) 38](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137250)  
[4.4实验步骤和内容 39](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137251)  
[4.4.1仿真环境下机器人建图（此处选用较常见的gmapping） 39](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137252)  
[4.4.2 MOWEN机器人实物建图（此处选用较常见的gmapping） 43](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137253)  
[4.5实验总结 46](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137254)  
[4.6实验参考结果 46](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137255)  
[实验五 基于激光雷达的室内导航 48](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137256)  
[5.1实验目的 48](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137257)  
[5.2实验设备 48](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137258)  
[5.3实验原理 48](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137259)  
[5.3.1仿真环境下机器人定位 48](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137260)  
[5.3.2仿真环境下机器人的导航 51](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137261)  
[5.4实验步骤和内容 55](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137262)  
[5.4.1 MOWEN机器人实物定位与导航 55](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137263)  
[5.5实验总结 72](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137264)  
[5.6实验参考结果 73](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137265)  
[5.7相关的测试代码 73](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137266)  
[实验六 基于RGB-D的人脸识别 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137267)  
[6.1实验目的 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137268)  
[6.2实验设备 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137269)  
[6.3实验原理 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137270)  
[6.3.1 运行相机 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137271)  
[6.3.2导入OPENCV 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137272)  
[6.3.3实验步骤与内容 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137273)  
[6.3.4人脸识别检测相关代码 74](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137274)  
[6.3.5 代码实测 79](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137275)  
[6.4实验总结 79](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137276)  
[6.5实验结果 79](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137277)  
[6.6相关的测试代码 80](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137278)  
[实验七 基于RGB-D的移动机器人室内建图 81](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137279)  
[7.1实验目的 81](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137280)  
[7.2实验设备 81](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137281)  
[7.3实验步骤和内容 81](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137282)  
[7.4实验步骤和内容 81](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137283)  
[7.5实验总结 84](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137284)  
[7.6实验参考结果 84](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137285)  
[7.7相关的测试代码 84](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137286)  
[实验八 基于RGB-D的移动机器人室内定位导航 85](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137287)  
[8.1实验目的 85](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137288)  
[8.2实验设备 85](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137289)  
[8.3实验原理 85](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137290)  
[8.4实验步骤和内容 88](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137291)  
[8.5实验总结 90](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137292)  
[8.6实验参考结果 90](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137293)  
[8.7 相关的测试代码 90](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137294)  
[实验九 基于图像的移动机器人物体跟踪 91](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137295)  
[9.1实验目的 91](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137296)  
[9.2实验设备 91](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137297)  
[9.3实验原理 91](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137298)  
[9.3.1编写源代码 91](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137299)  
[9.4实验步骤和内容 98](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137300)  
[9.4.1编译 98](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137301)  
[9.4.2编写launch文件 98](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137302)  
[9.4.3执行 103](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137303)  
[9.5实验总结 103](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137304)  
[9.6实验参考结果 103](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137305)  
[9.7相关的测试代码 104](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137306)  
[实验十 基于图像的移动机器人巡线运动实验 105](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137307)  
[10.1实验目的 105](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137308)  
[10.2实验设备 105](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137309)  
[10.3实验原理 105](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137310)  
[10.4实验步骤和内容 105](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137311)  
[10.5实验总结 114](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137312)  
[10.6实验参考结果 114](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137313)  
[10.7 相关的测试代码 115](https://moveit.yuque.com/vyk9pu/znzc/vrpitmxht1glgxoz#_Toc177137314)  

# 实验一.ROS系统的安装  

## 1.1实验目的  
掌握Ubuntu系统的安装和基本操作；  
掌握ROS系统的安装。  

## 1.2实验设备  
电脑一台。  

## 1.3实验原理  

### 1.3.1什么是Ubuntu？  
Ubuntu Desktop是由Canonical开发的Linux 发行版，由于其易用性，它是最受欢迎的发行版之一。它也是刚开始使用 Linux 的人的首选之一。Ubuntu 使用GNOME，它是 Linux 世界中最流行的桌面环境(DE) 之一。将 DE 视为画布（Linux 内核）之上的一幅画 。GNOME 是您和您的计算机以直观和视觉上吸引人的方式进行交互的地方。但是，GNOME 并不是您可以通过 Ubuntu 获得的唯一桌面环境。Ubuntu 有许多变体，称为“风味”，随其他桌面环境（如 KDE、LXQt、MATE 和 Xfce）一起提供。这为新手提供了很大的灵活性来尝试和体验不同的 DE，并选择他们最喜欢的那个，这使 Ubuntu 成为一个更灵活的操作系统。  

### 1.3.2 ROS是什么？  
ROS 是一个适用于机器人的开源的元操作系统。它提供了操作系统应有的服务，包括硬件抽象，底层设备控制，常用函数的实现，进程间消息传递，以及包管理。它也提供用于获取、编译、编写、和跨计算机运行代码所需的工具和库函数。在某些方面ROS相当于一种“机器人框架（robot frameworks）”类似的“机器人框架”有：Player，YARP，Orocos，CARMEN，Orca，MOOS和 Microsoft Robotics Studio。  
ROS 运行时的“蓝图”是一种基于ROS通信基础结构的松耦合点对点进程网络。ROS实现了几种不同的通信方式，包括基于同步RPC样式通信的服务（services）机制，基于异步流媒体数据的话题（topics）机制以及用于数据存储的参数服务器（Parameter Server）。想更加深入的解释这些概念，请参见概念综述。  
ROS并不是一个实时的框架，但ROS可以嵌入实时程序。Willow Garage的PR2机器人使用了一种叫做pr2_etherCAT的系统来实时发送或接收ROS消息。ROS也可以与Orocos实时工具包无缝集成。  

### 1.3.3 什么是虚拟机软件VMware Workstation？  
VMware Workstation（中文名“威睿工作站”）是一款功能强大的桌面虚拟计算机软件，提供用户可在单一的桌面上同时运行不同的操作系统，和进行开发、测试 、部署新的应用程序的最佳解决方案。VMware Workstation可在一部实体机器上模拟完整的网络环境，以及可便于携带的虚拟机器，其更好的灵活性与先进的技术胜过了市面上其他的虚拟计算机软件。对于企业的 IT开发人员和系统管理员而言， VMware在虚拟网路，实时快照，拖曳共享文件夹，支持 PXE 等方面的特点使它成为必不可少的工具。  
优点：VMware Workstation允许操作系统(OS)和应用程序(Application)在一台虚拟机内部运行。虚拟机是独立运行主机操作系统的离散环境。在 VMware Workstation 中，你可以在一个窗口中加载一台虚拟机，它可以运行自己的操作系统和应用程序。你可以在运行于桌面上的多台虚拟机之间切换，通过一个网络共享虚拟机(例如一个公司局域网)，挂起和恢复虚拟机以及退出虚拟机，这一切不会影响你的主机操作和任何操作系统或者其它正在运行的应用程序。  

## 1.4实验步骤和内容  

### 1.4.1 安装过程  
(1)Ubuntu镜像文件下载  
网络上存在大量的安装教程，例如CSDN，B站等，存在大量视频和图文教程，所以不再赘述，推荐下载Ubuntu 18.04下载地址如下：  
官网：  
[https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)  
网易镜像：  
[http://mirrors.163.com/ubuntu-releases/](http://mirrors.163.com/ubuntu-releases/)  
中科大镜像：  
[http://mirrors.ustc.edu.cn/ubuntu-releases/](http://mirrors.ustc.edu.cn/ubuntu-releases/)  
阿里云镜像：  
[http://mirrors.aliyun.com/ubuntu-releases/](http://mirrors.aliyun.com/ubuntu-releases/)  
北理工镜像：  
[http://mirror.bit.edu.cn/ubuntu-releases/](http://mirror.bit.edu.cn/ubuntu-releases/)  
浙江大学镜像：  
[http://mirrors.zju.edu.cn/ubuntu-releases/](http://mirrors.zju.edu.cn/ubuntu-releases/)  
清华大学镜像：  
[https://mirrors.tuna.tsinghua.edu.cn/](https://mirrors.tuna.tsinghua.edu.cn/)  
(2)安装虚拟机软件VMware Workstation  
官网下载安装即可，由于网络中存在大量的教程，可自行百度安装，官网地址：  
[https://www.vmware.com/cn/products/workstation-pro.html](https://www.vmware.com/cn/products/workstation-pro.html)  
(3)在ubuntu中安装ROS  
第一步：添加镜像源，示例为清华的镜像源  
sudo sh -c '. /etc/lsb-release && echo "deb [http://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu/](http://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu/) `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'  
第二步：设置密钥  
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654  
第三步：确保Debian 包索引是最新的  
```
sudo apt update  
```
第四步：安装  
桌面完整版（推荐）： 包含 ROS、rqt、rviz、机器人通用库、2D/3D 模拟器、导航以及 2D/3D 感知包。  
```
sudo apt install ros-melodic-desktop-full  
```
漫长的等待过后。  
第五步：初始化rosdep  
```
sudo rosdep init  
```
如果显示 sudo: rosdep: command not found，则运行命令安装依赖  
```
sudo apt install python-rosdep2  
```
之后，大概率出现一下如下错误：  
ERROR: cannot download default sources list from:  
[https://raw.githubusercontent.com/ros/rosdistro/master/rosdep/sources.list.d/20-default.list](https://raw.githubusercontent.com/ros/rosdistro/master/rosdep/sources.list.d/20-default.list)  
Website may be down.  
解决办法：  
首先，编辑文件 /usr/lib/python2.7/dist-packages/rosdep2/sources_list.py 第 294 行  
```
sudo gedit /usr/lib/python2.7/dist-packages/rosdep2/sources_list.py  
```
加入这行 url = "https://ghproxy.com/" + url， 注意缩进  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251604458-ae8ed9f5-0131-487d-be4f-876a5c5ad574.png?x-oss-process=image%2Fformat%2Cwebp)

  
接着修改sudo gedit /usr/lib/python2.7/dist-packages/rosdistro/__init__.py  
```
sudo gedit /usr/lib/python2.7/dist-packages/rosdistro/__init__.py  
```
在 https://raw.githubusercontent......... 前加入 [https://ghproxy.com/](https://ghproxy.com/)  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251604733-ce7ee238-0715-4d07-8554-312031793eea.png?x-oss-process=image%2Fformat%2Cwebp)

  
以同样的方式，在以下文件添加[https://ghproxy.com/](https://ghproxy.com/)  
```
sudo gedit /usr/lib/python2.7/dist-packages/rosdep2/gbpdistro_support.py
```  
第35行。  
```
sudo gedit /usr/lib/python2.7/dist-packages/rosdep2/sources_list.py
```  
第69行。  
```
sudo gedit /usr/lib/python2.7/dist-packages/rosdep2/rep3.py  
```
第39行。  
```
sudo gedit /usr/lib/python2.7/dist-packages/rosdistro/manifest_provider/github.py  
```
第68行、第119行。  
最后修改文件`/usr/lib/python2.7/dist-packages/rosdep2/gbpdistro_support.py`
```
sudo gedit /usr/lib/python2.7/dist-packages/rosdep2/gbpdistro_support.py  
```
在第206行处添加如下代码：  
gbpdistro_url = "https://ghproxy.com/" + gbpdistro_url  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251605051-c292af6c-38de-4b2b-8de5-eb56bc443f87.png?x-oss-process=image%2Fformat%2Cwebp)

  
第六步：文件修改好之后，重新执行sudo rosdep init，可以看到成功。  
第七步：根据第六步的指引，执行  
```
rosdep update  
```
第八步：如果第七步出现unable to process source [https://raw.githubusercontent.com/ros/rosdistro/master/releases/fuerte.yaml]  
则需要修改hosts文件  
sudo gedit /etc/hosts  
去到 IP查询网：ipaddress.com，将查询到的 IP 写到 hosts 文件中  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251605283-e80b582e-a0cb-4a06-a091-c47fabf4c368.png?x-oss-process=image%2Fformat%2Cwebp)

  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251605504-ac448b58-0a6d-4714-8b14-b9af2126b9ed.png?x-oss-process=image%2Fformat%2Cwebp)

  
更新一下，再次执行即可  
```
rosdep update  
```
第九步：设置环境变量  
```
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc  
source ~/.bashrc  
```
第十步：构建工厂依赖  
```
sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential  
```
第十一步：测试  
```
roscore  
```

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251605731-42515ebc-16fe-488d-a770-dc34f6e7bcf4.png?x-oss-process=image%2Fformat%2Cwebp)

  
若出现如图，则表明安装成功。  
注：倘若觉得以上过程过于麻烦，则可以百度“鱼香ROS”，进行一键安装，推荐安装的ROS版本为melodic。  

## 1.5实验总结  
通过本实验，可以让学生掌握Ubuntu系统的安装和基本操作，还掌握ROS系统的安装。  

## 1.6实验参考结果  
ROS内置了一些小程序，可以通过运行这些小程序以检测ROS环境是否可以正常运行：  
a.打开三个终端(ctrl + alt + t)  
b.在第一个终端运行：`roscore`  
c.在第二个终端运行：`rosrun turtlesim turtlesim_node`（此时会弹出图形化界面）  
d.在第三个终端运行：`rosrun turtlesim turtle_teleop_key`（在3中可以通过上下左右控制2中乌龟的运动）  
注意：键盘控制窗口必须在前台运行，否则无法控制乌龟运动。  
  
![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251612195-6f858cd2-f8be-4285-857e-7700a2945ec8.png?x-oss-process=image%2Fformat%2Cwebp)

  

![](https://cdn.nlark.com/yuque/0/2025/jpeg/12579779/1741251612448-1bfc91d5-6175-4413-b529-482153a26b20.jpeg?x-oss-process=image%2Fformat%2Cwebp%2Finterlace%2C1)

电话：025-8666-3889|18252059899  
邮箱：songhui@moveit.net.cn  
官网：www.moveit.net.cn  
地址：江苏省南京市雨花台区花神大道