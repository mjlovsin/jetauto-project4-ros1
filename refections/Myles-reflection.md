## Assessment questions

1. **What is the purpose of mapping in autonomous robots?**

   Mapping lets the robot build a map of its surroundings so that it can understand what generally should be there. The map then can be used to determine its location inside of it and plan a destination.

2. **What map representation is commonly used in ROS mapping?**

   ROS mapping commonly uses a 2D occupancy grid, where the environment is divided into occupied, free or unknown spaces.

3. **How does RViz help during mapping?**

   RViz allows us to monitor the mapping process so we know what obstacles/walls we've captured and what needs another pass to make sure we have an accurate map. We can observe this with the robot's position in correspondence with what the map has already drawn with the sensors, allowing us to take another pass if we missed an area.

4. **What can affect map accuracy? How do chairs, tables, doors, and windows appear?**

   Map accuracy can be affected by the robot's speed, sensors' ability, height of the robot and the height of the object. Sometimes chairs/tables it only sees the legs, which appear as points, but it doesn't take into account the robot's height and it may hit its "head". Doors can be an issue since they are an obstacle that can either be there or not be there. Windows can be an issue since LiDAR doesn't always pick up on the reflection since it can pass through.

5. **What role do robot sensors play in building the map?**

   LiDAR played the key role in building the map. It measures the distance by capturing the reflection of the laser and determining how long that took to reflect back. Otherwise, movement and turning helps estimate where they are relative. SLAM takes all this information and uses it to build an accurate map.

6. **What files are created when a map is saved, and what does each file do?**

   A PGM and YAML file were generated. The PGM file contains the visual of the grid, while the YAML contains the map's resolution and so forth.

7. **What could your group do to improve map quality**

   I think our group could have generated a better map by driving the robot slowly around the desks so we had an accurate view of each angle of the obstacles. As well as just generally driving slower, making multiple passes would have increased the map's accuracy. But otherwise, our robot worked with our map without an issue, so is it really required? Probably not.
