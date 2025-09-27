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
  
  

# 实验六 基于RGB-D的人脸识别  

## 6.1实验目的  
掌握face_detector软件包的使用；  
实现人脸识别。  

## 6.2实验设备  
Dabai_dcw2相机一台；  
无线键鼠一套；  
显示器一套。  

## 6.3实验原理  

### 6.3.1 运行相机  
进入newznzc_ws/src/OrbbecSDK_ROS路径，打开launch文件，在此路径下打开终端，输入：  
roslaunch dabai_dcw2.launch  
新建一个窗口输入：  
rqt_image_view  
在image View界面中，选择/camera/rgb/image_raw，就可以看见相机画面了。  

### 6.3.2导入OPENCV  
在ROS当中安装OpenCV：  
sudo apt-get install ros-kinetic-vision-opencv libopencv-dev python-opencv  

### 6.3.3实验步骤与内容  

### 6.3.4人脸识别检测相关代码  
基于Haar特征的级联分类器检测算法  
核心内容，如下所示:  
a.灰阶色彩转换  
b.缩小摄像头图像  
c.直方图均衡化  
d.检测人脸  
1）编写人脸识别Python文件  
face_detector.py  
```python
#!/usr/bin/env python  
# -*- coding: utf-8 -*-  
import rospy  
import cv2  
import numpy as np  
from sensor_msgs.msg import Image, RegionOfInterest  
from cv_bridge import CvBridge, CvBridgeError  
class faceDetector:  
def __init__(self):  
rospy.on_shutdown(self.cleanup);  
# 创建cv_bridge  
self.bridge = CvBridge()  
self.image_pub = rospy.Publisher("cv_bridge_image", Image, queue_size=1)  
# 获取haar特征的级联表的XML文件，文件路径在launch文件中传入  
cascade_1 = rospy.get_param("~cascade_1", "")  
cascade_2 = rospy.get_param("~cascade_2", "")  
# 使用级联表初始化haar特征检测器  
self.cascade_1 = cv2.CascadeClassifier(cascade_1)  
self.cascade_2 = cv2.CascadeClassifier(cascade_2)  
# 设置级联表的参数，优化人脸识别，可以在launch文件中重新配置  
self.haar_scaleFactor = rospy.get_param("~haar_scaleFactor", 1.2)  
self.haar_minNeighbors = rospy.get_param("~haar_minNeighbors", 2)  
self.haar_minSize = rospy.get_param("~haar_minSize", 40)  
self.haar_maxSize = rospy.get_param("~haar_maxSize", 60)  
self.color = (50, 255, 50)  
# 初始化订阅rgb格式图像数据的订阅者，此处图像topic的话题名可以在launch文件中重映射  
self.image_sub = rospy.Subscriber("input_rgb_image", Image, self.image_callback, queue_size=1)  
def image_callback(self, data):  
# 使用cv_bridge将ROS的图像数据转换成OpenCV的图像格式  
try:  
cv_image = self.bridge.imgmsg_to_cv2(data, "bgr8")  
frame = np.array(cv_image, dtype=np.uint8)  
except CvBridgeError, e:  
print e  
# 创建灰度图像  
grey_image = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)  
# 创建平衡直方图，减少光线影响  
grey_image = cv2.equalizeHist(grey_image)  
# 尝试检测人脸  
faces_result = self.detect_face(grey_image)  
# 在opencv的窗口中框出所有人脸区域  
if len(faces_result)&gt;0:  
for face in faces_result:  
x, y, w, h = face  
cv2.rectangle(cv_image, (x, y), (x+w, y+h), self.color, 2)  
# 将识别后的图像转换成ROS消息并发布  
self.image_pub.publish(self.bridge.cv2_to_imgmsg(cv_image, "bgr8"))  
def detect_face(self, input_image):  
# 首先匹配正面人脸的模型  
if self.cascade_1:  
faces = self.cascade_1.detectMultiScale(input_image,  
self.haar_scaleFactor,  
self.haar_minNeighbors,  
cv2.CASCADE_SCALE_IMAGE,  
(self.haar_minSize, self.haar_maxSize))  
# 如果正面人脸匹配失败，那么就尝试匹配侧面人脸的模型  
if len(faces) == 0 and self.cascade_2:  
faces = self.cascade_2.detectMultiScale(input_image,  
self.haar_scaleFactor,  
self.haar_minNeighbors,  
cv2.CASCADE_SCALE_IMAGE,  
(self.haar_minSize, self.haar_maxSize))  
return faces  
def cleanup(self):  
print "Shutting down vision node."  
cv2.destroyAllWindows()  
if __name__ == '__main__':  
try:  
# 初始化ros节点  
rospy.init_node("face_detector")  
faceDetector()  
rospy.loginfo("Face detector is started..")  
rospy.loginfo("Please subscribe the ROS image.")  
rospy.spin()  
except KeyboardInterrupt:  
print "Shutting down face detector node."  
cv2.destroyAllWindows()  
```
2）编写launch文件  
usb_cam.launch相机启动文件  
```xml
<launch>  
<node name="usb_cam" pkg="usb_cam" type="usb_cam_node" output="screen" >  
<param name="video_device" value="/dev/video0" />  
<param name="image_width" value="640" />  
<param name="image_height" value="480" />  
<param name="pixel_format" value="yuyv" />  
<param name="camera_frame_id" value="usb_cam" />  
<param name="io_method" value="mmap"/>  
</node>  
</launch> 
``` 
face_detector.launch人脸识别文件  
```xml
<launch>  
<include file="$(find robot_vision)/launch/usb_cam.launch"/>  
<node pkg="robot_vision" name="face_detector" type="face_detector.py" output="screen">  
<remap from="input_rgb_image" to="/usb_cam/image_raw" />  
<rosparam>  
haar_scaleFactor: 1.2  
haar_minNeighbors: 2  
haar_minSize: 40  
haar_maxSize: 60  
</rosparam>  
<param name="cascade_1" value="$(find robot_vision)/data/haar_detectors/haarcascade_frontalface_alt.xml" />  
<param name="cascade_2" value="$(find robot_vision)/data/haar_detectors/haarcascade_profileface.xml" />  
</node>  
</launch> 
``` 
face_detector.launch人脸识别启动文件  
```xml
<launch>  
<include file="$(find robot_vision)/launch/usb_cam.launch"/>  
<node pkg="robot_vision" name="face_detector" type="face_detector.py" output="screen">  
<remap from="input_rgb_image" to="/usb_cam/image_raw" />  
<rosparam>  
haar_scaleFactor: 1.2  
haar_minNeighbors: 2  
haar_minSize: 40  
haar_maxSize: 60  
</rosparam>  
<param name="cascade_1" value="$(find robot_vision)/data/haar_detectors/haarcascade_frontalface_alt.xml" />  
<param name="cascade_2" value="$(find robot_vision)/data/haar_detectors/haarcascade_profileface.xml" />  
</node>  
</launch>  
```

### 6.3.5 代码实测  
打开robot_vision进入launch文件，在终端打开输入：  
```
roslaunch face_detector.launch  
```
新建一个终端窗口输入：  
```
rqt_image_view  
```
在image View界面中，选择`/cv_bridge_image`，就可以实现人脸识别了。  

## 6.4实验总结  
通过本次实验，学生可以安装Astra相机驱动，掌握face_detector软件包的使用，实现人脸识别。  

## 6.5实验结果  
人脸识别效果如下图：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251609591-5a9f637d-e2bc-4cc4-858a-a888f4500029.png?x-oss-process=image%2Fformat%2Cwebp)

  

## 6.6相关的测试代码  
相关代码见工作空间5_face_detector。  
  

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

# 实验八 基于RGB-D的移动机器人室内定位导航  

## 8.1实验目的  
掌握移动机器人定位与路径规划方法；  
掌握ROS中ACML节点的使用方法；  
掌握navigation软件包的使用方法。  

## 8.2实验设备  
Dabai_dcw2相机一台；  
无线键鼠一套；  
显示器一套。  

## 8.3实验原理  
Navigation功能包集概述  
这是2D的导航功能包集，通过接收里程计数据、tf坐标变换树以及传感器数据，为移动机器人输出目标位置以及安全速度。概念层面上讲，导航功能包集是相当简单的。 它从里程计和传感器数据流获取信息，并将速度命令发送给移动基站（比如你的机器人）。但是，想要在任意机器人上使用导航功能包集可能有点复杂。使用导航功能包集的先决条件是，机器人必须运行ROS，有一个tf变换树，使用正确的ROS Message types发布传感器数据。而且，我们需要在高层为一个具有一定形状和动力学特点的机器人配置导航功能包集。  
acml：
	是一个针对在二维移动的机器人的基于概率定位系统。它实现了自适应蒙特卡罗滤波的定位方法，并使用粒子滤波器去跟踪在已知地图中机器人的位置。  
base_local_planner：
	这个包提供了Trajectory Rollout以及Dynamic Window两种在2D平面局部导航的方法。通过提供一个跟随的规划路径和一个代价地图，控制器生成速度指令并发送至机器人。它支持全向和非全向机器人，以及任何可以用多边形或圆描述的机器人轮廓，并且可以在launch文件中设置这些参数。这个包已经被封装好，可以通过nav_core包的BaseLocolPlanner接口来调用。  
carrot_planner：
	这个规划器是一个简单的全局规划器，可以通过nav_core::BaseGlobalPlanner 来进行调用，并且被move_base节点用作一个全局规划的插件。这个规划器从用户处采集到一个目标点，之后检查用户指定的目标点是否是障碍物，如果是的话沿着robot与目标点构成的向量向后退，直到找到一点没有障碍物位置。之后它会将此目标点作为目标发送给局部规划器和控制器。这个规划器允许机器人尽可能到达离用户指定的目标点最近的位置。  
clear_costmap_recovery：
	为导航包提供了一种自救行为，试图通过将代价地图还原成已知区域外的静态地图从而清除出空间。  
costmap_2d：
	通过激光或点云的数据，投影到2D平面上，创建代价地图，并可以设置膨胀半径。  
dwa_local_planner：
	局部规划器，提供动态窗口方法（ Dynamic Window Approach）在平面上局部导航。与base_local_planner类似。  
fake_localization：
	提供了一个简单节点fake_localization node，可以代替一个定位系统，并提供了acml包的ROS API的子集。由于较低的计算量，这个节点非常频繁的用于在仿真环境中提供完美的定位。这个节点将里程计数据转换为位置、粒子云，并以acml发布的数据格式发布。  
global_planner：
	全局路径规划节点。  
map_server：
	将代价地图作为ROS Service发布，提供了map_saver节点，可以通过命令行存储地图。  
move_base：
	提供了action动作的实现（actionlib包），即给定一个世界系下的目标位置，机器人会试图移动到该位置。另外，move_base节点中包含了两个代价地图（全局、局部），以及一个全局规划器和一个局部规划器，以便实现导航任务。  
move_base_msgs： 
	通过MoveBase.action文件定义产生的消息文件，用于actionlib与move_base的通信。  
move_slow_and_clear：
	为robot提供一种自救行为，即清除代价地图的信息并限制机器人速度，但这不绝对安全，robot可能会撞到某些障碍。但这是唯一一种可以与允许最大速度动态设置的局部规划器兼容的自救行为。  
nav_core：
	为robot实现导航任务提供了通用的接口，包括BaseGlobalPlanner，BaseLocalPlanner,， RecoveryBehavior interfaces等，这有利于方便的更新规划器或者自救行为的版本。  
navfn：
	全局规划器，提供了一个快速插值的函数，可以在起始点到目标点之间快速插值，并找到代价最小的一条路径。  
robot_pose_ekf：
	这个包用于估计robot的三维位置，利用扩展卡尔曼滤波的方法，建立了一个六维模型，联合了轮子里程计、IMU、视觉里程计的数据。  
rotate_recovery：
	提供了一种自救行为，通过旋转360度来清除空间。  
voxel_grid：
	提供一个有效的三维体素网格的实现  
导航框架  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251610206-4c795409-b95e-4a5f-bad8-340465b41d23.png?x-oss-process=image%2Fformat%2Cwebp)

  
这幅图描述了使用Navigation导航包的一个整体框架，其核心是move_base节点，包含了global_planner、local_planner、global_costmap、local_costmap、recovery_behaviors五个模块，move_base节点订阅tf（坐标系转换）、odom（里程计数据）、map（地图）、sensor datas（激光数据或点云）以及goal等话题，之后发布cmd_vel话题。  
- tf：利用ROS的tf工具发布坐标系之间的转换关系，包括：/map->/odom，/odom->/base_link，/base_link->/sensor等  
- odom：导航包需要用到里程计的数据，故需将其用tf工具和nav_msgs/Odometry消息发布出来  
- map：在导航前，最好可以提供一张全局的地图，因此需要我们提前创建（但这不是必须的）  
- sensor data：用于避障，建图等等，可以是激光雷达的平面数据或者是点云数据（sensor_msgs/LaserScan or sensor_msgs/PointCloud ）  
- goal：目标在全局地图中的坐标，用geometry_msgs/PoseStamped消息格式发布  
此外，move_base节点还提供了action动作的接口（即SimpleActionServer的实现，详细可见actionlib包），包括订阅了move_base/goal (move_base_msgs/MoveBaseActionGoal)，move_base/cancel (actionlib_msgs/GoalID)两个话题，并发布了move_base/feedback (move_base_msgs/MoveBaseActionFeedback)、move_base/status (actionlib_msgs/GoalStatusArray)、move_base/result (move_base_msgs/MoveBaseActionResult)等三个话题。因此用户可以自己写一个利用actionlib库写一个发布目标位置的节点。  
在熟悉完整个导航框架后，我们就可以开始依次做好相应的准备工作了。需要的步骤如下：  
1、搭建一个移动平台，使其订阅/cmd_vel话题，并发布odom里程计数据以及/odom->/base_link的tf数据？？  
2、将传感器数据（激光数据或RGB-D点云数据）发布出来  
3、创建地图，利用slam_gmapping或hector_slam的方法  
4、配置Navigation包，进行导航  

## 8.4实验步骤和内容  
#### （1）编写launch文件  
本实验在实验五的基础上进行修改，在nav_demo的launch文件中新建一个名为nav07_test_camera.launch的文件，文件内容具体如下：  
```xml
<!-- 集成导航相关的 launch 文件 -->  
<launch>  
  
<!-- 地图服务 -->  
<include file="$(find nav_demo)/launch/nav03_map_server.launch" />  
<!-- 加载雷达 -->  
<!--<include file="$(find lslidar_driver)/launch/lslidar_serial.launch" />-->  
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
<param name="base_frame" value="base_link"/>  
<param name="use_odom" value="false"/>  
<param name="publy_pose" value="true"/>  
<param name="publy_tf" value="true"/>  
</node>  
<!-- 启动AMCL节点 -->  
<include file="$(find nav_demo)/launch/nav04_amcl.launch" />  
<!-- 运行move_base节点 -->  
<include file="$(find nav_demo)/launch/nav05_path_dwa.launch" />  
<!-- 运行rviz -->  
<!--node pkg="rviz" type="rviz" name="rviz" args="-d $(find nav_demo)/config/single_nav.rviz" /-->  
  
<node pkg="tf" type="static_transform_publisher" name="base_to_camera_link"  
args="0.1 0.0 0.25 0.0 0.0 0.0 /base_link /camera_link 40" />  
  
</launch>  
```
#### （2）执行  
1实现上位机与底盘的通信，打开终端输入：  
```
python newt.py 
``` 
1启动相机,进入newznzc_ws/src/OrbbecSDK_ROS路径，在此路径打开终端输入：  
```
roslaunch dabai_dcw2.launch  
```
1启动定位导航，在nav_demo中打开launch文件，打开终端输入：  
```
roslaunch nav07_test_camera.launch  
```
1启动rviz，打开终端输入：  
```
rviz  
```
1在rviz中添加：  
3个Map，其Topic分别为/map、/move_base/global_costmap/costmap、/move_base/local_costmap/costmap；2个Path，其Topic分别为/move_base/DWAPlannerROS/global_plan、/move_base/DWAPlannerROS/local_plan；PoseArray，其Topic为/particlecloud；TF；LaserScan，其Topic为/scan，Size改为0.05。  
1导航的实现  
拖动2D Pose Estimate选择一个方向，使动态激光点云尽可能与构建的地图边缘重合；接着拖动2D Nav Goal选择一个方向实现自主导航。  

## 8.5实验总结  
通过本次实验，学生可以掌握移动机器人定位与路径规划方法，掌握ROS中ACML节点的使用方法，掌握navigation软件包的使用方法。  

## 8.6实验参考结果  
MOWEN机器人实物定位与路径规划结果如下图所示：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251610432-0a582152-0a2e-4c04-aba8-daaaeaf83c9e.png?x-oss-process=image%2Fformat%2Cwebp)

  

## 8.7 相关的测试代码  
见工作空间7_RGBD_navigation。  

# 实验九 基于图像的移动机器人物体跟踪  

## 9.1实验目的  
掌握KCFTracker软件包的使用；  
实现物体跟踪。  

## 9.2实验设备  
Dabai_dcw2相机一台；  
无线键鼠一套；  
显示器一套。  

## 9.3实验原理  

### 9.3.1编写源代码  
在yahboomcar_astra功能包下的src文件中，根据KCF目标跟踪算法编写C++代码，命名为KCF_Tracker.cpp，具体代码如下：  
```cpp
#include "KCF_Tracker.h"  
Rect selectRect;  
Point origin;  
Rect result;  
bool select_flag = false;  
bool bRenewROI = false; // the flag to enable the implementation of KCF algorithm for the new chosen ROI  
bool bBeginKCF = false;  
Mat rgbimage;  
Mat depthimage;  
const int &ACTION_ESC = 27;  
const int &ACTION_SPACE = 32;  
void onMouse(int event, int x, int y, int, void *) {  
if (select_flag) {  
selectRect.x = MIN(origin.x, x);  
selectRect.y = MIN(origin.y, y);  
selectRect.width = abs(x - origin.x);  
selectRect.height = abs(y - origin.y);  
selectRect &= Rect(0, 0, rgbimage.cols, rgbimage.rows);  
}  
if (event == 1) {  
// if (event == CV_EVENT_LBUTTONDOWN) {  
bBeginKCF = false;  
select_flag = true;  
origin = Point(x, y);  
selectRect = Rect(x, y, 0, 0);  
} else if (event == 4) {  
// } else if (event == CV_EVENT_LBUTTONUP) {  
select_flag = false;  
bRenewROI = true;  
}  
}  
ImageConverter::ImageConverter(ros::NodeHandle &n) {  
KCFTracker tracker(HOG, FIXEDWINDOW, MULTISCALE, LAB);  
float linear_KP=0.9;  
float linear_KI=0.0;  
float linear_KD=0.1;  
float angular_KP=0.5;  
float angular_KI=0.0;  
float angular_KD=0.2;  
this->linear_PID = new PID(linear_KP, linear_KI, linear_KD);  
this->angular_PID = new PID(angular_KP, angular_KI, angular_KD);  
// Subscrive to input video feed and publish output video feed  
image_sub_ = n.subscribe("/usb_cam/image_raw", 1, &ImageConverter::imageCb, this);  
depth_sub_ = n.subscribe("/camera/depth/image", 1, &ImageConverter::depthCb, this);  
Joy_sub_ = n.subscribe("/JoyState", 1, &ImageConverter::JoyCb, this);  
image_pub_ = n.advertise<sensor_msgs::Image>("/KCF_image", 1);  
pub = n.advertise<geometry_msgs::Twist>("/cmd_vel", 1);  
f = boost::bind(&ImageConverter::PIDcallback, this, _1, _2);  
pub.publish(geometry_msgs::Twist());  
server.setCallback(f);  
namedWindow(RGB_WINDOW);  
// namedWindow(DEPTH_WINDOW);  
this->linear_PID->Set_PID(linear_KP, linear_KI, linear_KD);  
this->angular_PID->Set_PID(angular_KP, angular_KI, angular_KD);  
}  
ImageConverter::~ImageConverter() {  
pub.publish(geometry_msgs::Twist());  
n.shutdown();  
pub.shutdown();  
image_sub_.shutdown();  
depth_sub_.shutdown();  
delete RGB_WINDOW;  
delete DEPTH_WINDOW;  
delete this->linear_PID;  
delete this->angular_PID;  
destroyWindow(RGB_WINDOW);  
// destroyWindow(DEPTH_WINDOW);  
}  
void ImageConverter::PIDcallback(yahboomcar_astra::KCFTrackerPIDConfig &config, uint32_t level) {  
ROS_INFO("linear_PID: %f %f %f", config.linear_Kp, config.linear_Ki, config.linear_Kd);  
ROS_INFO("angular_PID: %f %f %f", config.angular_Kp, config.angular_Ki, config.angular_Kd);  
minDist=config.minDist;  
this->linear_PID->Set_PID(float(config.linear_Kp), float(config.linear_Ki), float(config.linear_Kd));  
this->angular_PID->Set_PID(float(config.angular_Kp), float(config.angular_Ki), float(config.angular_Kd));  
this->linear_PID->reset();  
this->angular_PID->reset();  
}  
void ImageConverter::Reset() {  
bRenewROI = false;  
bBeginKCF = false;  
selectRect.x = 0;  
selectRect.y = 0;  
selectRect.width = 0;  
selectRect.height = 0;  
linear_speed = 0;  
rotation_speed = 0;  
enable_get_depth = false;  
this->linear_PID->reset();  
this->angular_PID->reset();  
pub.publish(geometry_msgs::Twist());  
}  
void ImageConverter::imageCb(const sensor_msgs::ImageConstPtr &msg) {  
cv_bridge::CvImagePtr cv_ptr;  
try {  
cv_ptr = cv_bridge::toCvCopy(msg, sensor_msgs::image_encodings::BGR8);  
}  
catch (cv_bridge::Exception &e) {  
ROS_ERROR("cv_bridge exception: %s", e.what());  
return;  
}  
cv_ptr->image.copyTo(rgbimage);  
setMouseCallback(RGB_WINDOW, onMouse, 0);  
if (bRenewROI) {  
if (selectRect.width <= 0 || selectRect.height <= 0)  
{  
bRenewROI = false;  
return;  
}  
tracker.init(selectRect, rgbimage);  
bBeginKCF = true;  
bRenewROI = false;  
enable_get_depth = false;  
}  
if (bBeginKCF) {  
result = tracker.update(rgbimage);  
rectangle(rgbimage, result, Scalar(0, 255, 255), 1, 8);  
circle(rgbimage, Point(result.x + result.width / 2, result.y + result.height / 2), 3, Scalar(0, 0, 255),-1);  
} else rectangle(rgbimage, selectRect, Scalar(255, 0, 0), 2, 8, 0);  
sensor_msgs::ImagePtr kcf_imagemsg = cv_bridge::CvImage(std_msgs::Header(), "bgr8", rgbimage).toImageMsg();  
image_pub_.publish(kcf_imagemsg);  
imshow(RGB_WINDOW, rgbimage);  
int action = waitKey(1) & 0xFF;  
if (action == 'q' || action == ACTION_ESC) this->Cancel();  
else if (action == 'r') this->Reset();  
else if (action == ACTION_SPACE) enable_get_depth = true;  
}  
void ImageConverter::depthCb(const sensor_msgs::ImageConstPtr &msg) {  
cv_bridge::CvImagePtr cv_ptr;  
try {  
cv_ptr = cv_bridge::toCvCopy(msg, sensor_msgs::image_encodings::TYPE_32FC1);  
cv_ptr->image.copyTo(depthimage);  
}  
catch (cv_bridge::Exception &e) {  
ROS_ERROR("Could not convert from '%s' to 'TYPE_32FC1'.", msg->encoding.c_str());  
}  
if (enable_get_depth) {  
int center_x = (int)(result.x + result.width / 2);  
int center_y = (int)(result.y + result.height / 2);  
dist_val[0] = depthimage.at<float>(center_y - 5, center_x - 5);  
dist_val[1] = depthimage.at<float>(center_y - 5, center_x + 5);  
dist_val[2] = depthimage.at<float>(center_y + 5, center_x + 5);  
dist_val[3] = depthimage.at<float>(center_y + 5, center_x - 5);  
dist_val[4] = depthimage.at<float>(center_y, center_x);  
float distance = 0;  
int num_depth_points = 5;  
for (int i = 0; i < 5; i++) {  
if (dist_val[i] > 0.4 && dist_val[i] < 10.0) distance += dist_val[i];  
else num_depth_points--;  
}  
distance /= num_depth_points;  
if (num_depth_points != 0) {  
if (abs(distance - minDist) < 0.1) linear_speed = 0;  
else linear_speed = -linear_PID->compute(minDist, distance);  
}  
rotation_speed = angular_PID->compute(320 / 100.0, center_x / 100.0);  
if (abs(rotation_speed) < 0.1)rotation_speed = 0;  
geometry_msgs::Twist twist;  
twist.linear.x = linear_speed;  
twist.angular.z = rotation_speed;  
pub.publish(twist);  
ROS_WARN("linear = %.3f,angular = %.3f", linear_speed, rotation_speed);  
ROS_ERROR("distance = %.3f,center_x = %d", distance, center_x);  
}  
// imshow(DEPTH_WINDOW, depthimage);  
waitKey(1);  
}  
void ImageConverter::Cancel() {  
this->Reset();  
ros::Duration(0.5).sleep();  
delete RGB_WINDOW;  
delete DEPTH_WINDOW;  
delete this->linear_PID;  
delete this->angular_PID;  
n.shutdown();  
pub.shutdown();  
image_sub_.shutdown();  
depth_sub_.shutdown();  
destroyWindow(RGB_WINDOW);  
// destroyWindow(DEPTH_WINDOW);  
}  
void ImageConverter::JoyCb(const std_msgs::BoolConstPtr &msg) {  
enable_get_depth = msg->data;  
}  
```
  

## 9.4实验步骤和内容  

### 9.4.1编译  
在yahboomcar_astra功能包中，打开终端，输入：  
catkin_make  
将编写好的KCF_Tracker.cpp进行编译。  

### 9.4.2编写launch文件  
1）astra.launch，启动相机  
```xml
<launch>  
<!-- "camera" should uniquely identify the device. All topics are pushed down  
into the "camera" namespace, and it is prepended to tf frame ids. -->  
<arg name="camera" default="camera" />  
<arg name="rgb_frame_id" default="$(arg camera)_rgb_optical_frame" />  
<arg name="depth_frame_id" default="$(arg camera)_depth_optical_frame" />  
<!-- device_id can have the following formats:  
"#n" : the nth device found, starts from 1  
"2@n" : the nth device on USB bus 2, n starts from 1  
"2bc5/0401@1/6" : uri in format <vendor ID>/<product ID>@<bus number>/<device number>  
"15120410023" : serial number -->  
<arg name="device_id" default="#1" />  
<arg name="bootorder" default="0" />  
<arg name="devnums" default="1" />  
<!-- By default, calibrations are stored to file://${ROS_HOME}/camera_info/${NAME}.yaml,  
where ${NAME} is of the form "[rgb|depth]_[serial#]", e.g. "depth_B00367707227042B".  
See camera_info_manager docs for calibration URL details. -->  
<arg name="rgb_camera_info_url" default="" />  
<arg name="depth_camera_info_url" default="" />  
<!-- Hardware depth registration -->  
<arg name="depth_registration" default="true" />  
<!-- Driver parameters -->  
<arg name="color_depth_synchronization" default="false" />  
<arg name="auto_exposure" default="true" />  
<arg name="auto_white_balance" default="true" />  
<!-- Arguments for remapping all device namespaces -->  
<arg name="rgb" default="rgb" />  
<arg name="ir" default="ir" />  
<arg name="depth" default="depth" />  
<!-- Optionally suppress loading the driver nodelet and/or publishing the default tf  
tree. Useful if you are playing back recorded raw data from a bag, or are  
supplying a more accurate tf tree from calibration. -->  
<arg name="load_driver" default="true" />  
<arg name="publish_tf" default="true" />  
<!-- Processing Modules -->  
<arg name="rgb_processing" default="true" />  
<arg name="debayer_processing" default="false" />  
<arg name="ir_processing" default="false" />  
<arg name="depth_processing" default="true" />  
<arg name="depth_registered_processing" default="true" />  
<arg name="disparity_processing" default="false" />  
<arg name="disparity_registered_processing" default="false" />  
<arg name="hw_registered_processing" default="true" if="$(arg depth_registration)" />  
<arg name="sw_registered_processing" default="false" if="$(arg depth_registration)" />  
<arg name="hw_registered_processing" default="false" unless="$(arg depth_registration)" />  
<arg name="sw_registered_processing" default="true" unless="$(arg depth_registration)" />  
<!-- Disable bond topics by default -->  
<arg name="respawn" default="false" />  
<!-- Worker threads for the nodelet manager -->  
<arg name="num_worker_threads" default="4" />  
<!-- Push down all topics/nodelets into "camera" namespace -->  
<group ns="$(arg camera)">  
<!-- Start nodelet manager -->  
<arg name="manager" value="$(arg camera)_nodelet_manager" />  
<arg name="debug" default="false" /> <!-- Run manager in GDB? -->  
<include file="$(find rgbd_launch)/launch/includes/manager.launch.xml">  
<arg name="name" value="$(arg manager)" />  
<arg name="debug" value="$(arg debug)" />  
<arg name="num_worker_threads" value="$(arg num_worker_threads)" />  
</include>  
<!-- Load driver -->  
<include if="$(arg load_driver)"  
file="$(find astra_camera)/launch/includes/device.launch.xml">  
<arg name="manager" value="$(arg manager)" />  
<arg name="device_id" value="$(arg device_id)" />  
<arg name="bootorder" value="$(arg bootorder)" />  
<arg name="devnums" value="$(arg devnums)" />  
<arg name="rgb_frame_id" value="$(arg rgb_frame_id)" />  
<arg name="depth_frame_id" value="$(arg depth_frame_id)" />  
<arg name="rgb_camera_info_url" value="$(arg rgb_camera_info_url)" />  
<arg name="depth_camera_info_url" value="$(arg depth_camera_info_url)" />  
<arg name="rgb" value="$(arg rgb)" />  
<arg name="ir" value="$(arg ir)" />  
<arg name="depth" value="$(arg depth)" />  
<arg name="respawn" value="$(arg respawn)" />  
<arg name="depth_registration" value="$(arg depth_registration)" />  
<arg name="color_depth_synchronization" value="$(arg color_depth_synchronization)" />  
<arg name="auto_exposure" value="$(arg auto_exposure)" />  
<arg name="auto_white_balance" value="$(arg auto_white_balance)" />  
</include>  
<!-- Load standard constellation of processing nodelets -->  
<include file="$(find rgbd_launch)/launch/includes/processing.launch.xml">  
<arg name="manager" value="$(arg manager)" />  
<arg name="rgb" value="$(arg rgb)" />  
<arg name="ir" value="$(arg ir)" />  
<arg name="depth" value="$(arg depth)" />  
<arg name="respawn" value="$(arg respawn)" />  
<arg name="rgb_processing" value="$(arg rgb_processing)" />  
<arg name="debayer_processing" value="$(arg debayer_processing)" />  
<arg name="ir_processing" value="$(arg ir_processing)" />  
<arg name="depth_processing" value="$(arg depth_processing)" />  
<arg name="depth_registered_processing" value="$(arg depth_registered_processing)" />  
<arg name="disparity_processing" value="$(arg disparity_processing)" />  
<arg name="disparity_registered_processing" value="$(arg disparity_registered_processing)" />  
<arg name="hw_registered_processing" value="$(arg hw_registered_processing)" />  
<arg name="sw_registered_processing" value="$(arg sw_registered_processing)" />  
</include>  
</group> <!-- camera -->  
<!-- Load reasonable defaults for the relative pose between cameras -->  
<include if="$(arg publish_tf)"  
file="$(find astra_camera)/launch/includes/astra_frames.launch">  
<arg name="camera" value="$(arg camera)" />  
</include>  
</launch>  
```
2）KCFTraceker.launch，启动物体跟踪  
```xml
<launch>  
<include file="$(find usb_cam)/launch/usb_cam-test.launch"/>  
<node name="KCF_Tracker" pkg="yahboomcar_astra" type="KCFTracker_node" required="true" output="screen"/>  
</launch> 
``` 

### 9.4.3执行  
在edu/8_motion_tracker/src/motion_tracke/yahboomcar_astra功能包中，进入launch在终端打开，输入：  
```
roslaunch KCFTraceker.launch  
```
在mbot_bringup功能包中，进入scripts_can_york在终端打开，输入：  
```
Python teleop_send_vel_mowen.py  
```

## 9.5实验总结  
通过本次实验，学生可以掌握KCFTracker软件包的使用，实现物体跟踪。  

## 9.6实验参考结果  
在rgb_img界面中，框定要跟踪的物体，如下图所示：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251610799-1d5f7407-c439-4e35-8840-08defd91dc53.png?x-oss-process=image%2Fformat%2Cwebp)

  
在相机视野中，缓慢向后移动框定的物体，小车就会自动跟踪物体向前移动，如下图所示：  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251611193-2872e371-95f3-4555-bcc9-83b5c2be5b74.png?x-oss-process=image%2Fformat%2Cwebp)

  

## 9.7相关的测试代码  
相关代码见8_motion_tracker。  
  
  
  
  
  

# 实验十 基于图像的移动机器人巡线运动实验  

## 10.1实验目的  
掌握follow_line软件包的使用；  
实现机器人的巡线运动。  

## 10.2实验设备  
Dabai_dcw2相机一台；  
无线键鼠一套；  
显示器一套。  

## 10.3实验原理  
MOWEN移动机器人深度相机巡线运动，具备可以随时识别多种颜色，并自主储存当前识别的颜色，根据检测识别的颜色循迹行驶，在循迹行驶的过程中，还可以实现实时避障的功能。  

## 10.4实验步骤和内容  
1编写follow_line.py  
```python
#!/usr/bin/env python2  
# encoding: utf-8  
import os  
import threading  
import math  
import rospkg  
from follow_common import *  
from std_msgs.msg import Bool  
from geometry_msgs.msg import Twist  
from dynamic_reconfigure.server import Server  
from dynamic_reconfigure.client import Client  
from sensor_msgs.msg import CompressedImage, LaserScan, Image  
from yahboomcar_linefollw.cfg import LineDetectPIDConfig  
# RED: 0, 85, 126, 9, 253, 255  
RAD2DEG = 180 / math.pi  
class LineDetect:  
def __init__(self):  
rospy.on_shutdown(self.cancel)  
rospy.init_node("LineDetect", anonymous=False)  
self.img = None  
self.circle = ()  
self.hsv_range = ()  
self.Roi_init = ()  
self.warning = 1  
self.Start_state = True  
self.dyn_update = False  
self.Buzzer_state = False  
self.select_flags = False  
self.Track_state = 'identify'  
self.windows_name = 'frame'  
self.ros_ctrl = ROSCtrl()  
self.color = color_follow()  
self.cols, self.rows = 0, 0  
self.Mouse_XY = (0, 0)  
self.img_flip = rospy.get_param("~img_flip", False)  
self.VideoSwitch = rospy.get_param("~VideoSwitch", False)  
self.hsv_text = rospkg.RosPack().get_path("yahboomcar_linefollw")+"/scripts/LineFollowHSV.text"  
Server(LineDetectPIDConfig, self.dynamic_reconfigure_callback)  
self.dyn_client = Client("LineDetect", timeout=60)  
self.scale = 1000  
self.FollowLinePID = (60, 0, 20)  
self.linear = 0.4  
self.LaserAngle = 30  
self.ResponseDist = 0.55  
self.PID_init()  
self.sub_scan = rospy.Subscriber('/scan', LaserScan, self.registerScan, queue_size=1)  
self.pub_rgb = rospy.Publisher("/linefollw/rgb", Image, queue_size=1)  
self.pub_Buzzer = rospy.Publisher('/Buzzer', Bool, queue_size=1)  
if self.VideoSwitch == False:  
from cv_bridge import CvBridge  
self.bridge = CvBridge()  
self.sub_img = rospy.Subscriber("/usb_cam/image_raw/compressed", CompressedImage, self.compressed_callback)  
def cancel(self):  
self.Reset()  
self.ros_ctrl.cancel()  
self.sub_scan.unregister()  
self.sub_img.unregister()  
self.pub_rgb.unregister()  
self.pub_Buzzer.unregister()  
print ("Shutting down this node.")  
if self.VideoSwitch==False:  
self.sub_img.unregister()  
cv.destroyAllWindows()  
def compressed_callback(self, msg):  
if not isinstance(msg, CompressedImage): return  
start = time.time()  
frame = self.bridge.compressed_imgmsg_to_cv2(msg, "bgr8")  
action = cv.waitKey(1) & 0xFF  
rgb_img, binary = self.process(frame, action)  
end = time.time()  
fps = 1 / (end - start)  
text = "FPS : " + str(int(fps))  
cv.putText(rgb_img, text, (30, 30), cv.FONT_HERSHEY_SIMPLEX, 0.6, (100, 200, 200), 1)  
if len(binary) != 0: cv.imshow(self.windows_name, ManyImgs(1, ([rgb_img, binary])))  
else: cv.imshow(self.windows_name, rgb_img)  
self.pub_rgb.publish(self.bridge.cv2_to_imgmsg(rgb_img, "bgr8"))  
def process(self, rgb_img, action):  
binary = []  
rgb_img = cv.resize(rgb_img, (640, 480))  
if self.img_flip == True: rgb_img = cv.flip(rgb_img, 1)  
if action == 32: self.Track_state = 'tracking'  
elif action == ord('i') or action == 105: self.Track_state = "identify"  
elif action == ord('r') or action == 114: self.Reset()  
elif action == ord('q') or action == 113: self.cancel()  
if self.Track_state == 'init':  
cv.namedWindow(self.windows_name, cv.WINDOW_AUTOSIZE)  
cv.setMouseCallback(self.windows_name, self.onMouse, 0)  
if self.select_flags == True:  
cv.line(rgb_img, self.cols, self.rows, (255, 0, 0), 2)  
cv.rectangle(rgb_img, self.cols, self.rows, (0, 255, 0), 2)  
if self.Roi_init[0]!=self.Roi_init[2] and self.Roi_init[1]!=self.Roi_init[3]:  
rgb_img, self.hsv_range = self.color.Roi_hsv(rgb_img, self.Roi_init)  
self.dyn_update = True  
else: self.Track_state = 'init'  
elif self.Track_state == "identify":  
if os.path.exists(self.hsv_text): self.hsv_range = read_HSV(self.hsv_text)  
else: self.Track_state = 'init'  
if self.Track_state != 'init' and len(self.hsv_range) != 0:  
rgb_img, binary, self.circle = self.color.line_follow(rgb_img, self.hsv_range)  
if self.dyn_update == True:  
write_HSV(self.hsv_text, self.hsv_range)  
params = {'Hmin': self.hsv_range[0][0], 'Hmax': self.hsv_range[1][0],  
'Smin': self.hsv_range[0][1], 'Smax': self.hsv_range[1][1],  
'Vmin': self.hsv_range[0][2], 'Vmax': self.hsv_range[1][2]}  
self.dyn_client.update_configuration(params)  
self.dyn_update = False  
if self.Track_state == 'tracking':  
if len(self.circle) != 0:  
threading.Thread(target=self.execute, args=(self.circle[0], self.circle[2])).start()  
else:  
if self.Start_state == True:  
self.ros_ctrl.pub_cmdVel.publish(Twist())  
self.Start_state = False  
return rgb_img, binary  
def onMouse(self, event, x, y, flags, param):  
if event == 1:  
self.Track_state = 'init'  
self.select_flags = True  
self.Mouse_XY = (x,y)  
if event == 4:  
self.select_flags = False  
self.Track_state = 'mouse'  
if self.select_flags == True:  
self.cols = min(self.Mouse_XY[0], x), min(self.Mouse_XY[1], y)  
self.rows = max(self.Mouse_XY[0], x), max(self.Mouse_XY[1], y)  
self.Roi_init = (self.cols[0], self.cols[1], self.rows[0], self.rows[1])  
def execute(self, point_x, color_radius):  
if self.ros_ctrl.Joy_active == True:  
if self.Start_state == True:  
self.PID_init()  
self.Start_state = False  
return  
self.Start_state = True  
if color_radius == 0: self.ros_ctrl.pub_cmdVel.publish(Twist())  
else:  
twist = Twist()  
b = Bool()  
[z_Pid, _] = self.PID_controller.update([(point_x - 320)/16, 0])  
if self.img_flip == True: twist.angular.z = -z_Pid  
else: twist.angular.z = +z_Pid  
twist.linear.x = self.linear  
if self.warning > 10:  
rospy.loginfo("Obstacles ahead !!!")  
self.ros_ctrl.pub_cmdVel.publish(Twist())  
self.Buzzer_state = True  
b.data = True  
self.pub_Buzzer.publish(b)  
else:  
if self.Buzzer_state == True:  
b.data = False  
for i in range(3): self.pub_Buzzer.publish(b)  
self.Buzzer_state = False  
self.ros_ctrl.pub_cmdVel.publish(twist)  
# rospy.loginfo("point_x: {},linear: {}, z_Pid: {}".format(point_x, twist.linear.x, twist.angular.z))  
def Reset(self):  
self.PID_init()  
self.Track_state = 'init'  
self.hsv_range = ()  
self.ros_ctrl.Joy_active =False  
self.Mouse_XY = (0, 0)  
self.ros_ctrl.pub_cmdVel.publish(Twist())  
rospy.loginfo("Reset succes!!!")  
def PID_init(self):  
self.PID_controller = simplePID(  
[0, 0],  
[self.FollowLinePID[0] / 1.0 / (self.scale), 0],  
[self.FollowLinePID[1] / 1.0 / (self.scale), 0],  
[self.FollowLinePID[2] / 1.0 / (self.scale), 0])  
def dynamic_reconfigure_callback(self, config, level):  
self.scale = config['scale']  
self.linear = config['linear']  
self.LaserAngle = config['LaserAngle']  
self.ResponseDist = config['ResponseDist']  
self.FollowLinePID = (config['Kp'], config['Ki'], config['Kd'])  
self.hsv_range = ((config['Hmin'], config['Smin'], config['Vmin']),  
(config['Hmax'], config['Smax'], config['Vmax']))  
write_HSV(self.hsv_text, self.hsv_range)  
print ("HSV: ", self.hsv_range)  
self.PID_init()  
return config  
def registerScan(self, scan_data):  
self.warning = 1  
if not isinstance(scan_data, LaserScan): return  
if self.ros_ctrl.Joy_active == True: return  
# 记录激光扫描并发布最近物体的位置（或指向某点）  
ranges = np.array(scan_data.ranges)  
# 按距离排序以检查从较近的点到较远的点是否是真实的东西  
# if we already have a last scan to compare to:  
for i in range(len(ranges)):  
angle = (scan_data.angle_min + scan_data.angle_increment * i) * RAD2DEG  
# if angle > 90: print "i: {},angle: {},dist: {}".format(i, angle, scan_data.ranges[i])  
# 通过清除不需要的扇区的数据来保留有效的数据  
if abs(angle) > (180 - self.LaserAngle):  
if ranges[i] < self.ResponseDist: self.warning += 1  
if __name__ == '__main__':  
line_detect = LineDetect()  
if line_detect.VideoSwitch==False:rospy.spin()  
else:  
capture = cv.VideoCapture(0)  
cv_edition = cv.__version__  
if cv_edition[0]=='3': capture.set(cv.CAP_PROP_FOURCC, cv.VideoWriter_fourcc(*'XVID'))  
else: capture.set(cv.CAP_PROP_FOURCC, cv.VideoWriter.fourcc('M', 'J', 'P', 'G'))  
capture.set(cv.CAP_PROP_FRAME_WIDTH, 640)  
capture.set(cv.CAP_PROP_FRAME_HEIGHT, 480)  
while capture.isOpened():  
start = time.time()  
ret, frame = capture.read()  
action = cv.waitKey(10) & 0xFF  
frame, binary = line_detect.process(frame, action)  
end = time.time()  
fps = 1 / (end - start)  
text = "FPS : " + str(int(fps))  
cv.putText(frame, text, (30, 30), cv.FONT_HERSHEY_SIMPLEX, 0.6, (100, 200, 200), 1)  
if len(binary) != 0: cv.imshow('frame', ManyImgs(1, ([frame, binary])))  
else:cv.imshow('frame', frame)  
if action == ord('q') or action == 113: break  
capture.release()  
cv.destroyAllWindows()  
```
在yahboomcar_linefollow功能包中新建名为scripts的文件，将编写好的follow_line.py放入其中。  
#### （2）编写follow_line.launch  
```xml
<launch>  
<arg name="VideoSwitch" default="true"/>  
<arg name="img_flip" default="false"/>  
<include file="$(find lslidar_driver)/launch/lslidar_serial.launch" />  
<include file="$(find usb_cam)/launch/usb_cam-test.launch" unless="$(arg VideoSwitch)"/>  
<node name="LineDetect" pkg="yahboomcar_linefollw" type="follow_line.py" output="screen" required="true" if="$(arg VideoSwitch)">  
<param name="img_flip" type="bool" value="$(arg img_flip)"/>  
<param name="VideoSwitch" type="bool" value="$(arg VideoSwitch)"/>  
<remap from="/usb_cam/image_raw/compressed" to="/usb_cam/image_raw/compressed"/>  
</node>  
</launch>  
```
#### （3）执行  
1）打开yahboomcar_linefollow功能包进入launch文件，在终端打开，输入：  
```
roslaunch follow_line.launch  
```
2）打开mbot_bringup功能包进入scripts_can_york文件，在终端打开，输入:  
```
python teleop_send_vel_mowen.py  
```
3）启动完毕后，系统默认【目标检测模式】，通过键盘按键控制：  
【r】：选色模式，可用鼠标选择要识别的颜色的区域（不能超过区域范围）。 【i】：目标检测模式。  
【q】：退出程序。  
【空格键】：循迹行驶。  

## 10.5实验总结  
通过本次实验，学生可以掌握follow_line软件包的使用，实现机器人的巡线运动。  

## 10.6实验参考结果  
在选色模式中，可用鼠标选择要识别的颜色的区域（不能超过区域范围），如下图所示，松开即开始识别。  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251611553-073d776d-4a7b-4e65-97cd-7fa9798e0963.png?x-oss-process=image%2Fformat%2Cwebp)

  
4）识别完成后，点击空格键，小车开始进行巡线运动，检测图像如下图：

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251611889-ef95a8a4-2c9b-4586-8126-e75e468ce0bf.png?x-oss-process=image%2Fformat%2Cwebp)

  

## 10.7 相关的测试代码  
相关代码见9_line_follow。  

![](https://cdn.nlark.com/yuque/0/2025/png/12579779/1741251612195-6f858cd2-f8be-4285-857e-7700a2945ec8.png?x-oss-process=image%2Fformat%2Cwebp)

  

![](https://cdn.nlark.com/yuque/0/2025/jpeg/12579779/1741251612448-1bfc91d5-6175-4413-b529-482153a26b20.jpeg?x-oss-process=image%2Fformat%2Cwebp%2Finterlace%2C1)

电话：025-8666-3889|18252059899  
邮箱：songhui@moveit.net.cn  
官网：www.moveit.net.cn  
地址：江苏省南京市雨花台区花神大道