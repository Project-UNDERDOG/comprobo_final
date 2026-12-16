---
layout: page
title: Mapping
---

Our goal for the mapper is to take in depth measurements from the ZED SDK in the form of a 3D point cloud, and use that to update a 2D map of the robot's surroundings. The mapper node subscribes to a point cloud of its surrounding surfaces, published by the ZED SDK, and listens for tf2 transforms between the point cloud's frame and the map frame. It publishes the map it creates as an occupancy grid.

![The mapper node subscribes to /point_cloud, /tf, and /tf_static, and publishes to /map](../assets/mapper_topics.svg)  
Figure 1: The mapper node subscribes to the point cloud and its transforms, and publishes to the map topic.

## Algorithm

### Overview
The state of the map is stored in the mapper node as a numpy array. A second attribute represents where in that array the origin of the map frame is. Each cell in the array can be any integer value between -1 and 100 where -1 represents unexplored areas, 0 represents empty areas, and 100 represents areas containing obstacles. Values from 1 to 99 represent varying levels of confidence that that cell has an obstacle.
As seen in Figure 2, when the map updates, it takes in the latest point cloud data and processes it as follows:
- It transforms the points from the camera frame to the map frame.
- It selects a subsection of the points that are a certain distance from the floor, which it counts as obstacles. These are the only points that are used going forward.
- It projects each point, and the position of the camera, into cells of the map array.
- It expands the map array so that it can fit the new points and the camera.
- It marks lines of cells from the camera to each point as empty, and the cell containing each point as occupied.

![The points in the point cloud are used to update the map](../assets/map_update.png)  
Figure 2: With the latest point cloud data, the mapper marks cells in the map as empty or occupied.

### Transformations
When the point cloud data comes in from the ZED SDK it's in the left camera's reference frame. Since the math the mapper needs to do on them makes the most sense in the map frame, the mapper transforms all points it receives into it. This is mostly done through the ZED SDK's localization and visual odometry, but that has a tendency to drift. This creates an issue where the mapper thinks points that represent the floor are high enough to be considered obstacles. To account for this, between reading the transform from the camera frame to the map frame, and applying it to the point cloud, the mapper sets the translational z value of the transformation to the height of the camera on the robot.

### Point Filtering
When filtering for the points to consider as obstacles we only take in points within a pre-determined range of z values. This way, no objects in the room, such as the ceiling, are put on the map unless the robot is actually able to collide with them. In this step we also programmed the mapper to disregard points that are too far from the camera. After a certain distance, around 3.5 to 4 meters, the depth values start to become less accurate. We also found that this helps when the camera is rotated slightly differently than the SDK thinks it is. This sometimes causes it to mark the floor as an obstacle at distances further from the camera.

### Point Projection
Projecting the points onto the map array starts by only counting the x and y values of each one. Since the map is two dimensional, there is no use for the vertical z value. Then, to figure out the indices of the cells each point is in, the mapper rounds the x and y values of each point down to the nearest integer. This is so all points within a cell are mapped to the same index. The indices of any point should always be less than or equal to their coordinate values. Then, to translate from the map's reference frame to that of the array, the index of the cell at the origin of the map frame is added to each point's calculated index. With this final step the mapper has the index of each cell in the array that each point is in.

### Map Expanding
As the robot explores more of its surroundings, it needs to expand its map so it has space to mark everything is sees. To do this, it takes the indices of the points, and position of the camera, each projected onto the map array. If any of theses are too close the bounds of the current array it needs to be padded. We wrote the mapper in such a way that it leaves a set distance of unexplored cells around the map at all times, to make navigation easier. In the navigation node, when a new map is taken in, it marks each cell with the distance from it to the nearest obstacle. When there isn't a buffer around the map, it can't mark all the cells around each obstacle, so the path finding algorithm believes it can drive straight through obstacles as long as the center of the robot is off the map. Once it knows how much the map needs to be expanded by in each direction it adds the required number of rows and/or columns to the top, bottom, left, and/or right of the array. To account for this, when rows or columns are added to the negative side of the array, the mapper increases the index of the origin of the map frame by the number of rows or columns everything in the array is moved over by.

### Cell Marking
When marking an unexplored cell as empty or occupied, the mapper sets its value to 0 or 100 respectively. However, when marking a cell that already has an occupancy value associated with it, the mapper finds the difference between the current value and the target value (0 or 100) and reduces that difference by a predefined fraction. This way, if there's a small amount of noise from the point cloud, and a stray point is added where it shouldn't be, the mapper is only slightly more confidant that there is obstacle there. This method essentially allows the mapper to take a weighted average of all the times that cell has been marked, where the weights get higher as the updates become more recent. This allows the mapper to account for moving obstacles; if, for example, it sees someone walk in front of the camera, it will be confidant that they are there when they are, but when they walk away and it re-scans the area they were in, and it will gradually realize that they're gone, and re-mark those cells as empty.

![A map of a room created with the mapper node](../assets/full_map.png)  
Figure 3: When the camera is shown an entire room, it's able to mark out the walls and obstacles within it.