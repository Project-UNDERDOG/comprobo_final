---
layout: page
title: Navigation
---

The job of the navigation node is, given a target point from the [gesture node](./gesture_recognition) and a map from the [mapper node](./mapping), to plan and execute a path from the current position to the target point without colliding with any obstacles. This node is an extension and improvement of the navigation work we did on our [previous project](https://github.com/rivques/maze_solving_neato/#navigation), using more complex algorithms and producing a higher-quality result.

![A flowchart describing the algorithm used by the navigation node](../assets/navigation/nav-flowchart.svg)

*A high-level look at the algorithm used by the navigation node.*

In simulation, this process looks something like this:

<iframe width="840" height="473" src="https://www.youtube-nocookie.com/embed/cCvpJxUQLxU?si=qHtcCna_FD8lFOHv" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

*A recording of the end-to-end trajectory planning and following process. The red arrow is the robot position, the green line is the planned trajectory, the red line is the executed trajectory, the pink point is the ideal position along the trajectory at the current time, and the blue point is the target position.*

(This video is a recording of the [`pathfinding_demo`](https://github.com/Project-UNDERDOG/underdog_behaviors/tree/main/bags/pathfinding_demo) bag file.)

## Trajectory Planning
The navigation node plans a new trajectory when it gets a target point or if it receives a new map and determines that the current trajectory would now collide with an obstacle.

### A* Search
The first stage of trajectory planning is an A* search. This finds a path from the current position to the target position that avoids obstacles. It takes into account the robot's size and, unlike a simple breadth-first search, it is able to prefer paths that are not directly next to an obstacle, which allows more room for error in path following.

![A plot of A* finding a path on a map](../assets/navigation/a-star.png)

*The result of an A\* search on an example map. The red line is the path found by A\*, and the circles are the robot's radius. Note that the path follows the middle of corridors where possible.*



### Path Smoothing
The path produced by A* is a series of waypoints that are very dense and very noncontinuous. To make it easier for the robot to follow the path, we first simplify it to a handful of key waypoints, then generate a continuous spline through those waypoints.

Path simplification is done by the [rdp](https://pypi.org/project/rdp/) library, which implements the Ramer-Douglas-Peucker algorithm. This algorithm iteratively reduces the number of points on a path by removing points that are within a certain distance of the line between their neighbors. This produces a simplified path that is still close to the original path.

![A GIF of the Ramer-Douglas-Peucker algorithm simplifying a path](../assets/navigation/rdp.gif)

*An animation of the Ramer-Douglas-Peucker algorithm simplifying a path. The width of the blue window is configurable, and determines how much the path is simplified. __Animation from the [rdp library docs](https://rdp.readthedocs.io/en/latest/).__*

Now that we have these keypoints, we can generate a Catmull-Rom spline through them. A Catmull-Rom spline is guranteed to have C1 continuity, which means that its velocity is continuous. This will allow the robot to follow the path more smoothly. Additionally, and unlike some other splines (e.g. Bezier), a Catmull-Rom spline is guaranteed to pass through all of its control points, which means that the robot will pass through all of the keypoints we generated.

![A plot of the smoothed spline on the map.](../assets/navigation/spline-smoothing.png)

*The original path from A\* (in green) and the smoothed spline (in red).*

One downside here is that this spline deviates from the original path slightly and has no knowledge of the obstacles on the map. This means that if we're in a tight space with a lot of keypoints, the spline could theoretically intersect with an obstacle that the A* search avoided. This is a downside of our approach that we did not address, but it didn't end up arising in our testing.

### Trajectory Retiming
At this point, we have a smooth path through the map. However, we don't have a time parameterization, which would tell us when to be at each point along the path. One approach would be to use a totally reactive path following algorithm like Pure Pursuit, but while Pure Pursuit was good enough when we tried it last project, it tended to cut corners and couldn't anticipate the path ahead of it.

Instead, we use the [toppra](https://hungpham2511.github.io/toppra/index.html) library to calculate a time parameterization for the path that respects the robot's velocity and acceleration limits. This algorithm, called Time-Optimal Path Parameterization based on Reachability Analysis, starts by working backwards along a discretization of the path, calculating the interval of velocities at each point that would allow the robot to reach the end of the path without violating velocity or acceleration limits. This is called the *controllable set.* Then, TOPP-RA works forwards along the path, computing the maximum velocity at each point that is within the controllable set and reachable from the previous point. (For more detail, see [the paper](https://www.researchgate.net/publication/318671280_A_New_Approach_to_Time-Optimal_Path_Parameterization_Based_on_Reachability_Analysis).) This produces a time paramaterization of the path that is as fast as possible while respecting the robot's limits.

One quirk of this approach is that, because the robot's velocity and acceleration limits are in its own frame (0.2m/s linear limit, ~2rad/s angular limit for the Neato), and the existing spline is in the x/y coordinates of the map frame, we need to convert the path into the robot's frame before handing it to TOPP-RA. This means that our trajectory is parameterized as $`r(t)`$ and $`\theta(t)`$, where $`r`$ is the distance along the path and $`\theta`$ is the angle of the robot relative to the path. At the end of all this, we end up with a trajectory that looks something like:

![A plot of the retimed trajectory on the map, and the position, velocity, and acceleration along the trajectory.](../assets/navigation/retimed-spline.png)

*A plot of the trajectory after retiming. On the left are the position, velocity, and acceleration profiles of the trajectory over time. On the right is the result of integrating the velocity of the trajectory in the map frame, to verify that the retiming doesn't significantly affect the geometry of the path. Note how the 0.2rad/s linear limit is clearly visible in the velocity plot, and at least one of the axes is usually at its acceleration limit.*

## Trajectory Following
Now that we have this nicely parameterized trajectory, we _could_ just blindly send its velocity commands to the robot. However, in the real world, there's any number of reasons that the robot might not follow the trajectory perfectly, so we need some mechanism to try and drive the robot back onto the trajectory. Fortunately, we're not the first people to have this problem, and there are a number of existing algorithms. We implemented a [Kanayama controller](https://ieeexplore.ieee.org/document/126006), which takes a reference position and velocity from the trajectory as well as the robot's current position. It then tries to correct the robot's position to better match the trajectory.

There's a good amount of background to the Kanayama controller, but ultimately it results in relatively simple control laws for linear and angular velocity (eq. 8 in the paper):

$$\begin{array}{l}
v = v_{r} \cos(\theta_{e}) + K_{x} x_{e} \\
\omega = \omega_{r} + v_{r} (K_{y} y_{e} + K_{\theta} \sin(\theta_{e}))
\end{array}$$

...where $`v`$ and $`\omega`$ are the output linear and angular velocities, $`v_r`$ and $`\omega_r`$ are the reference linear and angular velocities from the trajectory, $`x_e`$, $`y_e`$, and $`\theta_e`$ are the robot's position error in the robot frame, and $`K_x`$, $`K_y`$, and $`K_\theta`$ are tunable gains. $`K_x`$ controls how aggressively the robot tries to close a forward/backward gap, $`K_y`$ controls lateral correction, and $`K_\theta`$ controls angular correction and is effectively a damping gain on $`K_y`$.

## Testing
The trajectory planning system is tested by Pytest unit tests. Its logic is implemented independently of ROS, in the [nav_logic module](https://github.com/Project-UNDERDOG/underdog_behaviors/tree/main/underdog_behaviors/nav_logic), with tests in [test_path_planning.py](https://github.com/Project-UNDERDOG/underdog_behaviors/blob/main/test/test_path_planning.py). These tests individually verify each step of the planning process, and the end-to-end process is tested with several start and end points. Each test makes plots as part of its output, which assist with debugging and visually confirming that tests are doing what they should. Most of the plots on this page are these test outputs.

The trajectory following system is tested by running the robot in simulation and making sure that it in fact follows the path. Preliminary gain tuning was done in this way, and the demo at the top of this page is a recording of one of these test runs. Later on, this system was also tested and tuned on a real Neato, before integration with the greater project.

## Challenges
We knew that "go to a target point without colliding with obstacles" is far from a novel problem. This led to an approach of gluing together existing algorithms instead of trying to solve the problem completely from scratch. This generally worked quite well, and we wouldn't have achieved the quality of our final system if we hadn't drawn on prior art. However, this approach was not without its pitfalls. Most significantly, we don't have a truly deep understanding of all of the algorithms we used, which led to a few missteps in implementation that would have been avoided with better intuition. For example, we initially tried to select the reference point for the Kanayama controller based on the closest point on the trajectory to the robot, thinking this would give the best chance of recovery if we diverged. However, this led to the robot spiralling as the Kanayama controller wasn't able to drag the robot forward and just tried to get it horizontally back onto the path. We switched to the more obvious technique of selecting the reference point based on the elapsed time, as originally planned, instead of trying to be clever, and this worked much better. Additionally, our broad focus in this system, combined with limited time, meant that there's a number of edge cases at the interfaces between the different algorithms that we couldn't fully address. For one, there's the phenomenon mentioned above where smoothing to a spline causes obstacle collisions. Other fun issues include that we couldn't figure out how to generate a trajectory with a nonzero starting velocity, meaning we have to stop the robot before changing trajectories to navigate around a new obstacle, and rare but not insignificant issues with converting the path back into the map frame for path following. Ultimately none of these issues were enough to prevent the overall system from working, which meant that we prioritized solving other, larger problems.