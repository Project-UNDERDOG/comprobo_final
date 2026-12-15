---
layout: page
title: Milestone 2
---
This milestone represents two weeks of work since the start of our project. Our main goals were to get a version of each of the major sections of our project: mapping, gesture recognition, and path finding working independently. Moving forward for Milestone our main goal is to integrate these sections to form a cohesive working program. According to our goal we have split this milestone into three high level topics (one for each section of the code) and for each we report on the progress and continued goals moving forward.
## Mapping
The mapping subsystem is functional but not fully optimized in isolation. It receives 3D point cloud data from the ZED SDK and updates and publishes a live map of the area around the camera. Since Milestone 1 we have implemented the mapping functionality in its most basic form and made minor updates since the initial implementation to make it work better with the camera.

### Demo
By holding the camera at a steady height, about 30cm above the floor, and panning it around a room, the mapper node is able to create and publish a map of the room.

![Screenshot of rviz displaying a map created by the mapper node with an overlay of the true room layout](../assets/dorm_map.png)  
Figure 1: The map of the room generally matches the shape of the room itself, there is however noise in areas that haven't been explored much or have small objects.

As can be seen in Figure 1 the mapper is able to create a map of a room. It works best when it can see solid surfaces and struggles with thin objects like table legs and short objects on the floor. When there is a large object in the middle of the room, which there is in the Figure 1, there is noise behind the object on sides seen by the camera last.

### Algorithm
The mapper stores a numpy array representing its map. The mapper updates the map with the latest point cloud data from the ZED SDK each time the loop runs, then publishes it. First, the mapper filters the points, only using ones in a set height range close to where the robot should be. With these filtered points, the mapper first expands its map array such that the camera and all the points fit on the map. Next, assuming that the area between the camera and each point is clear of obstacles, it draws line segments from the camera to each point onto the array, marking all cells along it as empty. Finally, it marks all cells containing one or more points as obstacles.

### Updates
Since implementing the mapping algorithm we have been able to resolve a few issues with minor updates to the config files and code:
- The ZED SDK defines the map frame with the ground plane at z=0. We, however, found that it still publishes many points representing the floor at heights well above z=0. To account for the false obstacles this discrepancy creates we now filter out points below 0.2 meters on the z-axis.
- The depth values calculated by the ZED SDK are naturally not perfect. The SDK has a built-in configuration parameter for how confidant it must be in each point to publish it. We changed this parameter to reject more points, from a required 5% confidence to 50%. We also updated the configurations so it would use a more accurate model for calculating depth values.
- The camera we are using, the ZED Mini, has a reduced accuracy at further distances. We decided to implement a limit to the distance a point can be from the camera for it to be added to the map. This limit was set to two meters for the demo but we are actively experimenting with different values to see what works best.
- Interestingly, when we increased the resolution of the map grid to have more cells per meter, we found that this greatly improved the accuracy of the map. We will continue to push the limits of the resolution but are yet to be limited by computation time.
- We found that the visual odometry of the ZED SDK has some drift, most noticeably in the z direction. This causes the points that we use to come from a slice of the room that is misaligned with the true ground plane, resulting in either the mapper registering the floor as an obstacle, or not registering short objects as obstacles. Since creating the demo, we have implemented a fix for this. It clamps the point cloud's transform such that the camera frame is always at the height of the robot in the map frame.

### Testing
For ease of validation of the mapper node's logic we separated it into a class outside of the node. With this architecture we can easily store the state of the map in a regular, non-ROS, script. This way we can test the logic in an isolated, easily configurable, environment. So far we have used this for graphical testing of the mapper's update method.

![An empty occupancy field map array has been populated with two obstacles, the line of sight from the camera to each one has been marked as empty](../assets/test_update_map.png)  
Figure 2: When the map is updated with two points, the update method expands the map to fit the camera, at (1, 1), and both points. It then draws lines of empty cells from the camera to each point and marks the cells containing the points as obstacles.

To validate that the update method, which relies on the majority of the mapper's logic, we wanted to test that it worked as expected outside of the chaos of ROS. As seen in Figure 2, the update function works as expected for the two points used to update the map.

### Next Steps
The mapper, in it's current form, is almost ready to be integrated with the navigation and action recognition nodes. Before we do so we would like to test our latest updates to the code, play with the parameters, and attempt to make patches to any more issues we find. For integration we will need to first test the mapper on the real robot, which is much shakier than the conditions in which we have tested the mapper so far. We may need to account for this further if we find that it's an issue, but if we deem that it's too great of a problem we can fall back on mounting the camera on a sturdier command velocity controlled robot.

## Gesture Recognition
The Gesture Recognition section of our software is responsible for semantic analysis. Specifically we aim to recognize a set of predetermined. Whenever a gesture is recognized it is published on the `/gesture` topic.

### Goals
The goals for milestone two with respect to gesture recognition was to be able to recognize two gestures: an "attention" gesture, and a pointing gesture. We want to test this code in isolation for milestone 2. Both of these goals were achieved. 

### Demo
In this demo recording we preform the attention gesture (both hands over the head) then point at a location several times. The red sphere shows where the program detected us pointing. 

![Demo gif showing the program recognizing where we point](../assets/gesture_recognition.gif)

In this demo the sphere is always fairly close to where we are pointing, which we have deemed an acceptable level of accuracy for this stage

### Code
This function contains a small state machine shown in the below diagram

![Flow chart explaining the gesture recognition state machine](../assets/gesture_state_machine.png)

To determine if a gesture is being preformed we use the skeletons detected by the zed software. Specifically we subscribe to the topic `/zed/zed_node/body_trk/skeletons` which provides detected body skeletons in the Body 34 format. To learn more about the information published by the zed see [this guide](https://docs.stereolabs.com/docs/development/zed-sdk/modules/body-tracking).

To test for the attention gesture we simply test if both hand keypoints are above the head keypoint. To detect the point gesture is a bit more complicated. We use the keypoints for the right, shoulder, elbow, and wrist and find the best fit line using SVD. To determine if a person is pointing we test if the sum of the residuals is below a threshold. If the gesture is determined to be pointing we find where the best fit line intersects with the ground plane (found using the camera's hight provided by the odom to map transform). This intersection point is published as the target of the gesture.

### Next Steps

For milestone the main goal is to integrate this code with everything made in the other sections. Once that is done we plan to implement additional behaviors on the detection and execution side. I would also like to continue to tweak settings and my code to try to improve accuracy of gesture recognition.

## Navigation
The navigation subsystem is working in isolation. It successfully accepts a map, an initial pose, and a goal pose, and plans and executes a trajectory from the
initial pose to the goal pose while avoiding obstacles.

### Demo
This demo is using a Neato simulated by Gazebo. Theoretically, the navigation system should be able to run on any robot that reasonably accurately follows
/cmd_vel, with some retuning of gains.

This demo is included as [`src/underdog_behaviors/bags/pathfinding_demo` on that submodule's `navigation` branch](https://github.com/Project-UNDERDOG/underdog_behaviors/tree/navigation/bags/pathfinding_demo). 

Here is a recording of the demo:

<iframe width="840" height="473" src="https://www.youtube-nocookie.com/embed/cCvpJxUQLxU?si=qHtcCna_FD8lFOHv" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

*A recording of the end-to-end trajectory planning and following process. The red arrow is the robot position, the green line is the planned trajectory, the red line is the executed trajectory, the pink point is the ideal position along the trajectory at the current time, and the blue point is the target position.*

To play back the demo yourself:

1. Checkout the `navigation` branches of BOTH `Project-UNDERDOG/comprobo_final` and its submodule `src/underdog_behaviors`.
2. Open the correct rviz config with `pixi run rviz-nav`.
3. In a different terminal, playback the bagfile with `pixi run ros2 bag play ./src/underdog_behaviors/bags/pathfinding_demo/`.
4. If you want to try your own navigation, then instead of starting the bag file, start Gazebo with `pixi run gazebo-empty`, then the node itself with `pixi run ros2 launch underdog_behaviors navigate_sim.py map_yaml:=./src/underdog_behaviors/maps/test_maze.yaml`. After the navigation node initializes, use the "Set initial pose" and "Set goal pose" tools in Rviz to tell the navigator where to go.

### Code Testing
The trajectory planning code is tested primarily with [unit tests](https://github.com/Project-UNDERDOG/underdog_behaviors/blob/navigation/test/test_path_planning.py). These cover each substep of the path planning, as well as end-to-end tests which generate neat graphs like this:

![Graph of a path planned by the navigation system, with position, acceleration, and velocity plotted over time](../assets/path_planning_test_graph.png)

*Result of one of the end-to-end navigation tests. The map, planned path, and a few intermediates are in the top-right. The three plots on the left show position, velocity, and acceleration over time. The blue line on those plots is noted as "r", and is the distance of the robot along the path in meters (and its derivatives, linear velocity and acceleration). The orange line is the angular position of the robot in radians and its derivatives. The bottom-right graph plots r and theta versus path position, before retiming, which is an intermediate step in the path planning process. The reason that r and theta are used as the path coordinates is that the robot's control, and thus its velocity and acceleration limits, are in terms of linear and angular velocity in the robot frame.*

Trajectory following is tested primarily by integration tests, i.e. running the navigator, Gazebo, and Rviz, setting up some paths, and making sure the simulated robot reasonably follows them. This type of test is what is shown in the demo.

### Code
This code lives in the [`navigation` branch of the `src/underdog_behaviors` submodule](https://github.com/Project-UNDERDOG/underdog_behaviors/tree/navigation). The main node is `underdog_behaviors/navigator.py`, with params stored in `underdog_behaviors/nav_params.py`, and bulk of the logic in `underdog_behaviors/nav_logic/`. This allows for easier testing of the logic, since it doesn't rely on ROS2 messages or topics. 

The structure and ROS-facing part of this code is very similar to our [`maze_solver` node](https://github.com/rivques/maze_solving_neato/tree/main/src/maze_solver) from the machine vision project. The algorithms underlying it are completely different, and are theoretically more advanced and capable. Whereas the maze_solver used simple breadth-first search to find a path and pure pursuit to follow it, this node:
1. Uses weighted A* to find a path that is far from obstacles.
2. Uses the [Ramer-Douglas-Peucker algorithm](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm) (provided by the [rdp](https://pypi.org/project/rdp/) library) to simplify the path from a large number of cells to a few key waypoints.
3. Uses Catmull-Rom splines to generate a smooth trajectory through the waypoints.
4. Uses Time-Optimal Path Parameterization based on Reachability Analysis (provided by the [toppra](https://pypi.org/project/toppra/) library) to retime that spline to conform to the robot's velocity and acceleration limits.
5. Uses a [Kanayama controller](https://ieeexplore.ieee.org/document/126006) to follow that trajectory and correct for deviations.

Overall, this produces smoother motion that should also choose paths with more room for error, and be better able to accurately follow those paths, especially after small disturbances. However, the added complexity is substantial, and this system does expect _some_ level ability for the robot to follow /cmd_vel, and for the map to not be noisy with false obstacles. The navigation system also can't plan a trajectory starting with a nonzero velocity, so if we want to reroute while the robot is moving, we'll need to either stop or figure out how to convince TOPPRA to start with a nonzero velocity.

### Next Steps
The next steps for navigation is integration with the other components. This will involve the development of the orchestrator node, and likely the addition of a few topics to assist with communicating trajectory progress, or perhaps even an action server. Also, the navigation node needs to be tested on a real robot, and ideally the robot dog itself, as soon as possible. This will also involve converting the node to run off of Zed /pose updates instead of Neato /odom updates.
