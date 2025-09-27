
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
  
  
  
  
  
