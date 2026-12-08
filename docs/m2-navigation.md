## Navigation
The navigation subsystem is working in isolation. It successfully accepts a map, an initial pose, and a goal pose, and plans and executes a trajectory from the
initial pose to the goal pose while avoiding obstacles.

### Demo
This demo is using a Neato simulated by Gazebo. Theoretically, the navigation system should be able to run on any robot that reasonably accurately follows
/cmd_vel, with some retuning of gains.

This demo is included as [`src/underdog_behaviors/bags/pathfinding_demo` on that submodule's `navigation` branch.](https://github.com/Project-UNDERDOG/underdog_behaviors/tree/navigation/bags/pathfinding_demo). 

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

![Graph of a path planned by the navigation system, with position, acceleration, and velocity plotted over time](./assets/path_planning_test_graph.png)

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

Overall, this produces smoother motion that should have more room for error. However, the added complexity is substantial, and this system does expect _some_ level ability for the robot to follow /cmd_vel, and for the map to not be noisy with false obstacles. The navigation system also can't plan a trajectory starting with a nonzero velocity, so if we want to reroute while the robot is moving, we'll need to either stop or figure out how to convince TOPPRA to start with a nonzero velocity.

### Next Steps
The next steps for navigation is integration with the other components. This will involve the development of the orchestrator node, and likely the addition of a few topics to assist with communicating trajectory progress, or perhaps even an action server. Also, the navigation node needs to be tested on a real robot, and ideally the robot dog itself, as soon as possible. This will also involve converting the node to run off of Zed /pose updates instead of Neato /odom updates.