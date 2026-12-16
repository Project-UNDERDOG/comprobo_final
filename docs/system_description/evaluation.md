---
layout: page
title: System Evaluation
---

## Evaluation of the Mapper Node
### Testing
To validate that the mapper node works we mostly utilized rviz and the ZED Mini camera. Most tests involved running the ZED SDK, the mapper, and rviz2, to see how the mapper related the point cloud from the ZED SDK, to the map plane. This worked for the bulk of our tests but we occasionally wanted to test more isolated cases. To do this we made a class separate from the node that stored the state of the map and had methods to update it. This was so we could call those methods from a testing script that we used when we needed to test only a few sample points at a time.

### Limitations
For the purposes of the demonstration, the mapper node works as needed. If it received perfect data from the ZED SDK, it too would work perfectly. The SDK however, does not publish perfect data. We have accounted for many of the major issues this has caused. We account for noise by taking a weighted average of the latest updates to each map grid cell; we account for imperfect distance measurements by discounting any points below a set height from the floor; and we account for odometry drift in the z-axis by assuming the camera's height is constant. We do however frequently run into issues when we let the mapper run for too long. Given enough time, the position of the camera published by the ZED SDK usually jumps around the map. When this happens the relationship between the map and the scan data changes. When it re-scans areas, they are on different parts of the map. It usually only diverges by the order of magnitude of a foot in translation or 15 degrees in rotation, but this greatly impacts the quality of the map and requires a complete re-scan. If we had more time to work on the project, the next step for the mapper would be to find a way around this issue and begin looking into other rare issues with the data the mapper receives.