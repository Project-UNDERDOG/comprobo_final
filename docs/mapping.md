---
layout: page
title: Mapping
---

Our goal for the mapper is to take in depth measurements from the ZED SDK in the form of a 3D point cloud and use that to update a 2D map of the robot's surroundings. The mapper node subscribes to the point cloud that the ZED SDK publishes and listens for tf2 transforms between the point cloud's frame and the map frame. It publishes the map it creates as an occupancy grid which is subscribed to by the navigator node.

![The mapper node subscribes to /point_cloud, /tf, and /tf_static, and publishes to /map](assets/mapper_topics.svg)  
Figure 1: The mapper node subscribes to the point cloud and its transforms, and publishes to the map topic.

## Algorithm

### Overview
The state of the map is stored in the mapper node as a numpy array and a variable representing the where in that array the origin of the map frame is. Each cell in the array can be any integer value between -1 and 100 where -1 represents unexplored areas, 0 represents empty areas, and 100 represents areas containing obstacles. Values from 1 to 99 represent varying levels of confidence that that cell has an obstacle.
As seen in Figure 2, when the map updates, it takes in the latest point cloud data and processes it as follows:
- It transforms the points from the camera frame to the map frame.
- It selects a subsection of the points that are a certain distance from the floor to count as obstacles. These are the only points that are counted going forward.
- It projects each point, and the position of the camera, onto the ground plane and into cells of the map array.
- It expands the map array so that it can fit all the new points, and the camera, on the map with an extra buffer around them to help with navigation.
- It marks lines of cells from the camera to each point as empty, and the cell containing each point as occupied.

![The points in the point cloud are used to update the map](assets/map_update.png)  
Figure 2: With the latest point cloud data, the mapper marks cells in the map as empty or occupied.

### Transformations
When the point cloud data comes in from the ZED SDK it's in the left camera's reference frame. Since the math the mapper needs to do on them makes the most sense in the same frame as the map array, the it transforms all points it receives to the map frame. This is mostly done through the ZED SDK's localization and visual odometry but that has a tendency to drift. This creates an issue where the mapper thinks points from the floor are high enough to be considered obstacles. To account for this, between reading the transform from the camera frame to the map frame and applying it to the point cloud, the mapper sets the translational z value of the transformation to a constant that we determined based on the height we expect the camera to be.

### Point Filtering
When filtering for the points that we believe should be considered obstacles we only take in points within a pre-determined range of z values. This way, no objects in the room, such as the ceiling, are put on the map unless the robot is actually able to collide with them. In this step we also programmed the mapper to disregard points that are too far from the camera. After a certain distance, around 3.5 to 4 meters, the depth values start to become less accurate. We also found that this helps when the camera is rotated slightly differently than the SDK thinks it is. This sometimes causes it to mark the floor as an obstacle at further distances from the camera.

### Point Projection
Projecting the points on to the map array starts by only counting the x and y values of each one. Since the map is two dimensional there is no use for the vertical z value. Then, to figure out the index of the cell each point is in, the mapper rounds the x and y values of each point down to the nearest integer. This is so all points within a cell will go to the same index. The indices of any point should always be less than or equal to their coordinate values. Then, to translate from the map's reference frame to that of the array, the index of the cell at the origin of the map frame is added to each point's calculated index.

### Map Expanding
As the robot explores more of its surroundings it needs to expand its map so it has space to mark down everything is sees. To do this is takes the indices of the points, and position of the camera, each projected onto the map array. If any of theses are too close the bounds of the current array it needs to be padded. We wrote the mapper to leave a set distance of unexplored cells around the map at all times to make navigation easier. In the navigation node, when a new map is taken in, it marks each cell with the distance from it to the nearest obstacle. When there isn't a buffer around the map, it can't mark all the cells around each obstacle so the path finding algorithm believes it can drive straight through obstacles as long is they're off the map. Once it knows how much it needs to expand the map in each direction it adds the required number of rows and/or columns to the top, bottom, left, and/or right of the array. To account for this, when rows or columns are added to the negative side of the array it increases the index of the origin of the map frame by that value.

### Cell Marking
When marking an unexplored cell as empty or occupied the mapper sets its value to 0 or 100 respectively. However, when marking a cell that already has an occupancy value associated with it, the mapper finds the difference between the current value and the target value (0 or 100) and reduces that difference by a predefined fraction. This way, if there is a small amount of noise from the point cloud, and a stray point is added where it shouldn't be, the mapper is only slightly more confidant that there is obstacle there. This method essentially allows the mapper to take a weighted average of all the times that cell has been marked where the weights get higher as the updates become more recent. This allows the mapper to account for moving obstacles; if, for example, it sees someone walk in front of the camera it will be confidant that they are there when they are but when they walk away and it re-scans the area they were in, it will realize that they're gone and re-mark those cells as empty.

![A map of a room created with the mapper node](TODO)  
Figure 3: When the camera is shown an entire room, it's able to mark out the walls and obstacles within it.