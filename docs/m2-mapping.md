## Mapping
The mapping subsystem in functional but not optimized in isolation. It receives 3D point cloud data from the ZED SDK and updates and publishes a live map of the area around the camera. Since Milestone 1 the mapping functionality has been implemented in its most basic form and minor updates have been made since implementation to make it work better with the camera.

### Demo
By holding the camera at a steady height, about 30cm above the floor, and panning it around a room, the mapper node is able to create and publish a map of the room.

![Screenshot of rviz displaying a map created by the mapper node with an overlay of the true room layout](./assets/dorm_map.png)  
Figure 1: The map of the room generally matches the shape of the room itself, there is noise in areas that haven't been explored much or have small objects.

As can be seen in Figure 1 the mapper is able to create a map of a room. It works best when it can see solid surfaces and struggles with thin objects like table legs and short objects on the floor. When there is a large object in the middle of the room, which there is in the Figure 1, there is noise behind the object on sides seen by the camera last.

### Algorithm
The mapper stores a numpy array representing its map, it updates it before publishing the map with the latest point cloud data from the ZED SDK. First, the mapper filters the points, only using ones in a set height range close to where the robot should be. With these filtered points, the mapper first expands its map array such that all the points fit on the map. Next, assuming that the area between the camera and each point is clear of obstacles, it draws line segments from the camera to each point onto the array, marking all cells along it as empty. Finally, it marks all cells containing one or more points as obstacles.

### Updates
Since implementing the mapping algorithm we have been able to resolve a few issues with minor updates to the config files and code:
- The ZED SDK defines the map frame with the ground plane at z=0. We however, found that it still published many points representing the floor at heights well above this. To account for the false obstacles this discrepancy created we filtered out points below 0.2 meters on the z-axis.
- The depth values calculated by the ZED SDK are naturally not perfect and it has a built-in configuration for how confidant in each point it must be to publish it. We changed this configuration to reject more points, from a required 5% confidence to 50%. We also updated the configurations so it would use a more accurate model for calculating depth values.
- The camera we are using, the ZED Mini, has a reduced accuracy at further distances. We decided to implement a limit to the distance a point can be from the camera for it to be added to the map. This limit was set to two meters for the demo but we are actively experimenting with different values to see what works best.
- Interestingly, when we increased the resolution of the map grid to have more cells per meter, we found that this greatly improved the accuracy of the map. We will continue to push the limits of the resolution but are yet to be limited by computation time.
- We found that the visual odometry of the ZED SDK has some drift, most noticeably in the z direction. This causes the height range of points we use to become misaligned with the true ground plane, resulting in either the mapper registering the floor as an obstacle or not registering short objects as obstacles. Since creating the demo, we have implemented a fix for this. It clamps the point cloud's transform such that the camera frame is always at the height of the robot in the map frame.

### Testing
For ease of validating the mapper node's logic we separated it into a class separate from the node. With this architecture we can easily store the state of the map in a regular, non-ROS, script. This way we can test the logic in an isolated, easily configurable, environment. So far we have used this for graphical testing of the mapper's update method.

![An empty occupancy field map array has been populated with two obstacles, the line of sight from the camera to each one has been marked as empty]('./assets/test_update_map.png')  
Figure 2: When the map is updated with two points the update method expands the map to fit the camera, at (1, 1), and both points. It then draws lines of empty cells from the camera to each point and marks the cells containing the points as obstacles.

To validate that the update method, which relies on the majority of the mapper's logic, we wanted to test that it worked as expected outside of the chaos of ROS. As seen in Figure 2 the update function works as expected for the two points used to update the map.

### Next Steps
The mapper, in it's current form, is almost ready to be integrated with the navigation and action recognition nodes. Before we do so we would like to test our latest updates to the code, play with the parameters, and attempt to make patches to any more issues we find. For integration we will need to first test the mapper on the real robot, which is much shakier than we have tested with so far. We may need to account for this further if we find that it is an issue but if we deem that it is too great of a problem we can fall back on mounting the camera on a sturdier command velocity controlled robot.
