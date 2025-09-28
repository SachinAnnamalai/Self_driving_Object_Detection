# Object Detection
ROS2 Object Detection(Team Elite).

## Contributors
([@Team Elite](https://git.hs-coburg.de/The_ELITE/TheElite_Main.git))

## Component Description
This system leverages real-time image analysis to detect objects, people, and other vehicles around a car as it moves towards the designated pick-up points. The system outputs bounding boxes around identified objects and confidence of detected object.

The block diagram below illustrates the connected components and hardware involved in the object detection process:

<p align="center">
  <img src="images/Module 2 - Frame 16.jpg" />
</p>

## Table of Contents
- [Nodes](#nodes)
- [Installation](#installation)
- [Evaluation](#Evaluation)
- [Conclusion](#conclusion)


## Nodes
### Node: `Object_Detection`
#### Topics

| **Topic Name**            | **Input/Output**    | **Message Type**             | **Description** |
|---------------------------|---------------------|------------------------------|-----------------|
| `/realsense`         | **Input**  | `raw_images`  |'raw input images' |Raw images from intel realsense camera
| `/detectnet/detections`     | **Output**   | `vision_msgs/Detection2DArray`     |Detection data (Bounding box, confidence score, Class IDs) |



## Installation

1. Clone the repository:
```bash
   git clone https://github.com/dusty-nv/ros_deep_learning.git
```
2. Build the package:
```bash
   colcon build
   source install/setup.bash
```
3. Launch the RealSense Camera:
```bash
   ros2 launch realsense2_camera rs_launch.py
```
3. For launching detectnet:
```bash
   ros2 launch ros_deep_learning detectnet.ros2.launch
```

## Evaluation

Evaluating the DetectNet model involves assessing its accuracy in distinguishing different objects to determine its reliability and effectiveness.

Our scenario evaluates the DetectNet model's performance in detecting multiple objects. In the bar graph illustrated below, The Y-axis represents the objects, while the X-axis shows their confidence levels. Cars and traffic lights are detected with high confidence, whereas the potted plant has lower confidence despite being closer to the camera. The mannequin, even at a short distance, shows very low detection confidence, highlighting the model's challenges with less common object types. These findings are further detailed in the accompanying [@vedio](https://streamable.com/ulznuj).

<p align="center">
  <img src="images/object detection bar graph.png" />
</p>


In this below frame, the model successfully detects a person with a high confidence level of 93.9%. The image below demonstrates object detection in action. The car is detected with a confidence level of 73.2%, and the bounding box is accurate, highlighting the model's ability to detect vehicles and human detection. However, the potted plant remains undetected in this scenario, indicating that certain smaller or less prominent objects in the background may be overlooked by the model. This could be an area for improvement.

<p float="left">
  <img src="images/car_1.png" width="500" />     <img src="images/person_1.png" width="500" /> 
 </p> 

In the below image highlights the model's ability to detect multiple objects simultaneously. It identifies a car with 87.7% confidence, a person with 92.1% confidence, and a potted plant with 96.4% confidence. Notably, the potted plant is detected successfully when closer to the camera, demonstrating the model's capability for recognizing smaller objects when proximity is favorable.


<p align="center">
  <img src="images/terminal_snip.png" />
  <img src="images/diff_obj1.png" />
</p>

## Scenario of object detection (vedio link)
([object detection vedio link](https://streamable.com/ulznuj))
 

## Conclusion of Evaluation

The evaluation of the DetectNet model reveals varying levels of accuracy in object detection. While the model demonstrates reliability in detecting cars and persons with moderate to high confidence, it often struggles with distant or less prominent objects, such as potted plants. Improvements are needed to enhance the detection of critical objects like traffic lights and small obstacles, as well as to address inconsistencies in object recognition. Future work should focus on refining the model's accuracy and consistency to ensure a more robust system.



