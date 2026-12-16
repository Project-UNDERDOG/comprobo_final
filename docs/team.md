---
layout: page
title: Team
---

## Members

### Harlan
Harlan worked on the gesture recognition node for this project. Additionally, he wrote the orchestration node and CADed the camera mounts.

[GitHub Account](https://github.com/HarlanHaller)

### Austin
Austin worked on the mapping node for this project.

[GitHub Account](https://github.com/awoolf07)

### River
River worked on the navigation and path planning node for this project.

[GitHub Account](https://github.com/rivques/)


## Goals

### Austin's Goals
My goal going into this project was to implement a mapping algorithm, and learn everything necessary to do so. The plan, since the beginning of the project, was for me to write the entire mapper node, and that's what I did. Along the way I learned how to interface with the ZED SDK to read point cloud data. I learned how to take in tf2 transforms, and use them to transform the point cloud. I also learned how to store a map as an array, and publish it as an occupancy grid. By the end of the project I was confident in my ability to navigate using the ZED SDK, tf2, and occupancy grids.

### River's Goals
My learning goals this semester were *Conventions and practices of robotics programming*, *Production and integration of multi-author software*, and *Familiarization and positive use of generative AI*. I made progress on all of these goals throughout this project, but I'm proudest of my progress with conventions and practices. In working on the navigation system, I learned about a significant number of algorithms that solve problems I've experienced before but tried to solve myself. This project was the first time I had the math and robotics knowledge to understand the existing algorithms well enough to use them. TOPP-RA is an especially cool algorithm to me, I bet I'll do something with it in FunRobo. Multi-author software and genAI usage were relevant, but not particularly different from previous projects - for collaboration, the three of us designed clear interfaces at the start of the project, then developed our components independently, and integrated them together at the end. For genAI, I used copilot tab-complete to fill out a lot of the low-level code while designing architecture myself, which continues to be my preferred balance of an appreciable speed boost without losing understanding of the codebase.

### Harlan's Goals
The learning goals of mine that are applicable to this project are: **ROS design competency** and **Robot Vision Competency**. For ROS design competency I have learned how to integrate with a new robotics platform - the ZED M stereo camera. Learning how to interface with this device, its setup and its topics provided and interesting challenge. Additionally, for this project I learned a lot more about ROS tf2 frames. I learned how to create, manipulate and publish my own transforms for this project, which is a key skill to have for ROS development. For my vision learning goal I spent time interfacing with a new type of computer vision, keypoint based vision. I have not worked with a system that has used any algorithms or neural networks to create keypoints recognizing a body or similar before. Integrating my code with another system and learning that system quirks proved an interesting challenge. While I did not expand my theoretical knowledge in this aspect very much I did get to get more practical practice within this field.