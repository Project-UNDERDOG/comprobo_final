---
layout: page
title: Gesture Recognition
---

<style>
    .horizontal {
        display: flex;
    }
    .horizontal img {
        min-width: 0;
    }
</style>

The goal of the section of our program is to recognize gestures performed by a person in view of the camera and interpret those gestures to perform behaviors based on them. Our initial intent was to implement several gestures however we only ended up only implementing two behaviors. First we watch for the “attention” gesture, which signals to the program to watch the skeleton with that id for a gesture. The additional gesture the program might find once at attention is the “pointing” gesture. The pointing gesture is published with a target point, in this case indicating where the tracked person is pointing.

## Data

The data we used to perform gesture recognition is provided by the ZED ros stereo node. This node provided body recognition and tracking using neural networks. The ZED node outputs the skeletons it tracks in 3 different ways, Body 18, Body 34 and Body 38\. The number simply refers to the number of keypoints produced to represent each body. To learn more about the body tracking option see [this](https://docs.stereolabs.com/docs/development/zed-sdk/modules/body-tracking) docs page. We use Body 34, the default option for this project. This gives us skeletons as shown below in rviz.

<div class="horizontal">
<img src="../assets/gesture-recognition/attention_gesture.png" alt="Image from rviz of the attention gesture being preformed">
<img src="../assets/gesture-recognition/ZED_Body_34.png" alt="Diagram showing the index of each keypoint in Body 34">
</div>

*The left image shows a skeleton in rviz preforming the attention gesture. The right image shows the ZED Body 34 keypoints with indexes*

The data provided by the ZED is pretty good but certainly not perfect. For instance it has difficulty placing keypoints in the arm when pointing at the camera. The accuracy is also good but not perfect. We have found that especially at high distances the ZED does not provide a particularly accurate estimate for position. This affects the performance of this node by making it less accurate and more inconsistent. In future work we could implement some sort of data filtering or perhaps sensor fusion with some other distance measurement to improve results.

Additionally, the ZED camera provided its key points in 3D space relative to the camera, specifically the left camera tf frame. For some purposes this is ok, however, as we have the camera tilted the reference frame is tilted relative to the floor. This makes finding where a vector intersects with the floor (to find where we are pointing) much more difficult. To address this we transform the skeleton from the camera frame to the map frame, which remains parallel to the floor. We implement a custom helper function to do this transformation as the skeleton3D does not have a provided tf2 implementation.

## Orchestration Node

The `action_recognition` node holds most of the computation for gesture recognition. However, a small portion, the invoking behaviors when a specific gesture is published is handled by the `orchestration_node`. This node subscribes to the `/gesture` topic. Whenever a gesture is published it performs an action based on the gesture. This node was also designed for expansion to additional gestures, but in its current state it only triggers anything on a published pointing gesture. When a pointing gesture is published this node publishes the target of the gesture on the `/goal_pose`. Publishing a point here triggers the path planning node to start navigating to this point.

The orchestration node has one additional function. Both the zed camera and the neato publishes their own tree of tf frames. By default this will leave us with one tree that goes map \-\> zed\_odom \-\> children and one tree that starts with odom (from the neato) and has its children.  We need to unify these trees for the purposes of the navigation node and general good practice.

Below is an abstracted view of the tf tree as it starts out. We want to establish a relationship between the map frame and the neato’s odom frame. What we know is the transform between the map frame and the zed\_odom frame, and critically the transform between the camera link and neato baselink, because we measured it.   
![Diagram showing illustrating the transformation we have and want to find](../assets/gesture-recognition/Frames_diagram.drawio.svg)
*Diagram showing an abstracted form of the transform with the transforms we have and want to get*

At the start of our program base link and camera link will be guaranteed to start at their respective odometry frames. Using this fact we know the transform between the zed\_odom frame and the odom frame at time equals 0\. Now, using the map \-\> zed\_odom transform and the zed\_odom to odom transform we can create the map \-\> odom transform. This gives us the nice completed tree as seen below.

![Diagram generated by tf2 view frames](../assets/gesture-recognition/frames_diagram.svg)
*Diagram of complete tf2 frame tree. Generated by* `ros2 run tf2_tools view_frames`

## State machine

The gesture recognition code is split into two parts, code that takes in a skeleton and recognizes gestures, and code that gets skeletons to the recognition functions and interprets the output. The state machine performs the latter function. The below diagram gives a visual overview of the state machine.

![Diagram of state machine for gesture recognition node](../assets/gesture_state_machine.png)

*Diagram showing the state machine for the gesture recognition node*

When the program starts it is not at attention so it will not look for any gestures but the gesture recognition gesture. Whenever we receive a new skeleton in this state we check if it is performing the attention gesture. If we are performing the attention gesture we transition to the attention state and record the time. Each time new skeleton data is published, we run it through the main gesture recognition function. If we find a gesture we publish it, otherwise we check if we have timed out. A timeout occurs when it has been more than 5 seconds since we recognized the attention gesture. If we either time out or recognize a gesture we return to waiting for the attention gesture. 

## Attention Gesture

Detecting the attention gesture is very simple. We pull from the keypoints as described in the ZED docs to obtain the 3D position of the hands and the head. A skeleton is considered to be performing the attention gesture if both hand key points are above the head. This gesture benefits from being very simple. It is easy to perform, reliably detected, and importantly not often accidentally performed. For an image of a skeleton performing the attention gesture see the first image on this page.

## Pointing Gesture

The point gesture is more complicated to recognize. For this gesture we only use the right shoulder elbow and wrist keypoints. The first step in recognizing this gesture is to determine if these key points are co-linear. To help illustrate the math for this gesture we have created a visualization in Matlab. Example keypoints (not from data, set by us) are shown in blue. To do this we first find the average position (or centroid) of our keypoints and find the mean subtracted data. The centroid is shown in the example below in red. We run the numpy svd function to find the major component vectors of our data. These vectors are all perpendicular and capture variance in the data starting with the most variance then decreasing. The first column vector in the returned matrix V represents the vector that captures the most variation in the data, starting from the centroid this is our line of best fit in 3D. This vector is shown yellow.  
![Matlab figure demonstrating svd to find line of best fit](../assets/gesture-recognition/svd_vis.png)
*Matlab 3D plot showing a few sample keypoints (in blue), the centroid (in red),l the vector representing the line of best fit (in orange) and the intersection with the ground (in purple)*

We want a gesture to count as pointing if the keypoints of the arm are suitably co-linear. To test for this we find the reprojection error by projecting each point onto this line and the finding the distance to the original point. If the sum of reprojection errors is below a threshold we consider the gesture to be pointing.

Once we have identified the gesture as pointing we find where the vector intersects with the ground plane. Finding the intersection of a line with a plane of set z height is simple algebra once the z height is known, but finding the z height of the ground is not trivial in our program. As far as we can tell from the zed camera docs, the map reference frame should be set such that the ground plane is z=0 within the map frame. However, that has empirically not been accurate. To account for this we can use the fact that we know the height of the camera above the ground. We can get the height of the camera within the map frame from the transform data. We can then subtract the height of the camera above the ground to find the height of the ground plane in the map. Once we have this we can find where the line of best intersects this plane to find where we are pointing at.

## Demo

The below gif demonstrates the program in action. In this demo the camera is held stationary, and the height above ground was adjusted accordingly.

![Gif demo of gesture recognition in action](../assets/gesture_recognition.gif)
*Demo video showcasing testing the gesture recognition node*