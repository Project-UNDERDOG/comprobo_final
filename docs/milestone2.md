---
layout: page
title: Milestone 2
---
## Gesture Recognition
The Gesture Recognition section of our software is responsible for semantic analysis. Specifically we aim to recognize a set of predetermined. Whenever a gesture is recognized it is published on the `/gesture` topic.

### Goals
The goals for milestone two with respect to gesture recognition was to be able to recognize two gestures: an "attention" gesture, and a pointing gesture. We want to test this code in isolation for milestone 2. Both of these goals were achieved. 

### Demo
In this demo recording we preform the attention gesture (both hands over the head) then point at a location several times. The red sphere shows where the program detected us pointing. 

![Demo gif showing the program recognizing where we point](./assets/gesture_recognition.gif)

In this demo the sphere is always fairly close to where we are pointing, which we have deemed an acceptable level of accuracy for this stage

### Code
This function contains a small state machine shown in the below diagram

![Flow chart explaining the gesture recognition state machine](./assets/gesture_state_machine.png)

To determine if a gesture is being preformed we use the skeletons detected by the zed software. Specifically we subscribe to the topic `/zed/zed_node/body_trk/skeletons` which provides detected body skeletons in the Body 34 format. To learn more about the information published by the zed see [this guide](https://docs.stereolabs.com/docs/development/zed-sdk/modules/body-tracking).

To test for the attention gesture we simply test if both hand keypoints are above the head keypoint. To detect the point gesture is a bit more complicated. We use the keypoints for the right, shoulder, elbow, and wrist and find the best fit line using SVD. To determine if a person is pointing we test if the sum of the residuals is below a threshold. If the gesture is determined to be pointing we find where the best fit line intersects with the ground plane (found using the camera's hight provided by the odom to map transform). This intersection point is published as the target of the gesture.

### Next Steps

For milestone the main goal is to integrate this code with everything made in the other sections. Once that is done we plan to implement additional behaviors on the detection and execution side. I would also like to continue to tweak settings and my code to try to improve accuracy of gesture recognition.