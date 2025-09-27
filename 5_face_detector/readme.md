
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
  
