---
layout: page
title: System Evaluation
---

## Overall

Overall our robot preformed fairly inconsistently. We had frequent issues do the ZED camera and ZED stereo node both being unstable. It was often that we would have to fully unplug the camera and plug it back in along with completely stopping the ROS daemon to get out of some odd bug. It would usually take us 3 or 4 tries of running our program before it started properly when fully integrated. With this constantly slowing down our testing we were not able to polish our code to the extent we would have liked. As it stands now the code can work given good conditions, and unfortunately, a bit of good luck with the camera. However, there is still a lot of room to improve the robot, if we had additional time to work on it.

## Evaluation of Navigation Node

The navigation node performs well enough, though it has several edge cases that could not be ironed out. The trajectory planning is verified by unit tests, the trajectory following is verified by integration tests, and overall performance is verified by end-to-end system testing. Notable edge cases include inconsistencies in following very linear paths, likely due to velocity discontinuity, logical errors around driving in unmapped space very near to mapped obstacles, and failing to detect a new collision on a map update because that process assumes the robot has zero size. While all of these are imperfections, they don't arise particularly often. As long as they don't, the navigation works very well, successfully planning and executing smooth, generally collision-free paths, and performing better than our basic breadth-first-search and pure-pursuit approach from previous projects we've worked on. 

## Evaluation of Gesture Recognition Node

Gesture recognition is consistently able to detected when a person is preforming the attention gesture or is pointing. Where it breaks down is on the accuracy of the pointing. To test this node individually we had the camera held in a set position and pointed to various places and determined if the program accurately detected the location we pointed at. When doing this it worked quite well. However, once everything was integrated the node preformed much worse. It would still detect the general area we were pointing at but it would not be very accurate. I believe that because the zed was mounted in a worse position and was moving around it degraded the performance from our testing. From my testing we are pretty sure most of the inaccuracy comes from the data provided by the ZED itself not the math we are doing to calculate. Moving forward we could apply some filtering logic to get better accuracy from our data.

## Evaluation of the Mapper Node

### Testing
To validate that the mapper node works we mostly utilized rviz and the ZED Mini camera. Most tests involved running the ZED SDK, the mapper, and rviz2, to see how the mapper related the point cloud from the ZED SDK, to the map plane. This worked for the bulk of our tests but we occasionally wanted to test more isolated cases. To do this we made a class separate from the node that stored the state of the map and had methods to update it. This was so we could call those methods from a testing script that we used when we needed to test only a few sample points at a time.

### Limitations
For the purposes of the demonstration, the mapper node works as needed. If it received perfect data from the ZED SDK, it too would work perfectly. The SDK however, does not publish perfect data. We have accounted for many of the major issues this has caused. We account for noise by taking a weighted average of the latest updates to each map grid cell; we account for imperfect distance measurements by discounting any points below a set height from the floor; and we account for odometry drift in the z-axis by assuming the camera's height is constant. We do however frequently run into issues when we let the mapper run for too long. Given enough time, the position of the camera published by the ZED SDK usually jumps around the map. When this happens the relationship between the map and the scan data changes. When it re-scans areas, they are on different parts of the map. It usually only diverges by the order of magnitude of a foot in translation or 15 degrees in rotation, but this greatly impacts the quality of the map and requires a complete re-scan. If we had more time to work on the project, the next step for the mapper would be to find a way around this issue and begin looking into other rare issues with the data the mapper receives.
