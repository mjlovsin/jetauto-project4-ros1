## Assessment questions
1. What is the purpose of mapping in autonomous robots?

   Mapping creates a representation of the robot's surroundings so it can understand the environment, plan routes, avoid obstacles, and navigate autonomously.

2. What map representation is commonly used in ROS mapping?

   A 2D occupancy grid.

3. How does RViz help during mapping?

   RViz visualizes the map as SLAM builds it and displays sensor data and the robot's estimated position, helping the operator monitor coverage and spot mapping problems in real time.

4. What can affect map accuracy? How do chairs, tables, doors, and windows appear?

   Accuracy can be affected by sensor noise or limited range, localization drift, fast or abrupt movement, reflective surfaces, and moving obstacles. Chairs and tables may appear as obstacles where the sensor detects them, but due to sensor's height limit, even though there's obstacles, the sensor could not detect them. Therefore, we blocked some area with backpacks to make a L shape route. 

5. What role do robot sensors play in building the map?

   Sensors provide measurements of nearby surfaces and obstacles. SLAM combines those measurements with estimates of the robot's movement and position to place observations in the map.

6. What files are created when a map is saved, and what does each file do?

   A `.pgm` image stores the occupancy-grid map, and a `.yaml` file stores map metadata such as resolution, origin, and the image filename so ROS can interpret the map.