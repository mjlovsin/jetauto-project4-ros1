# Project 4 Reflection: JetAuto Mapping

**Name:** Avery Lyu  
**Stu#:** 183244235  
**Course:** SDR520  

---

## Assessment questions

1. **What is the purpose of mapping in autonomous robots?**  
   Mapping builds a representation of the robot’s surroundings so the robot can understand the environment, localize itself, plan paths, avoid obstacles, and navigate autonomously.

2. **What map representation is commonly used in ROS mapping?**  
   A 2D occupancy grid, where each cell is free, occupied, or unknown.

3. **How does RViz help during mapping?**  
   RViz shows the occupancy grid as SLAM builds it, together with sensor data (such as LaserScan) and the robot’s estimated pose. That live view helps the operator check coverage, spot missing regions, and notice problems such as sparse returns or unclear walls while driving.

4. **What can affect map accuracy? How do chairs, tables, doors, and windows appear?**  
   Accuracy can be affected by sensor noise or limited range, localization drift, fast or abrupt motion, reflective surfaces, and moving people or objects. Chairs and tables often appear as scattered black points or small clusters because a 2D LiDAR only sees one horizontal plane and mainly detects legs, not tabletops. Doors can look like openings or temporary walls depending on whether they are open. Windows can be incomplete or unstable because laser returns may pass through or reflect poorly. In our setup, furniture alone did not form a clear corridor, so the instructor suggested using backpacks to block gaps and create a stronger L-shaped route for the LiDAR.

5. **What role do robot sensors play in building the map?**  
   Sensors provide the measurements SLAM needs. LiDAR supplies range data to nearby surfaces; odometry/TF estimates how the robot moves. SLAM combines both to place observations into the occupancy grid.

6. **What files are created when a map is saved, and what does each file do?**  
   Saving the map creates a `.pgm` image of the occupancy grid and a `.yaml` metadata file with resolution, origin, thresholds, and the image filename so ROS can reload the map correctly. Our saved map image is `explore.pgm` (about 384 x 800 cells at roughly 0.025 m/pixel).

---

## Reflection

### What our group did
Our group mapped an assigned classroom zone with JetAuto using gmapping SLAM, teleoperation, and live RViz monitoring. Instead of mapping the entire room at once, we built a temporary **L-shaped corridor** with a board as a wall and backpacks as gap blockers. The planned motion was **drive forward, then turn right** toward a destination area near desks/walls. The map was saved as `explore.pgm` / related map files and later annotated for submission evidence.

### Setup note (instructor tip)
Desk legs and open gaps are hard for a low 2D LiDAR to treat as a continuous boundary. Following the instructor’s suggestion, we used **backpacks to block gaps** so the robot would see a clearer corridor and follow an L-route more reliably. That physical setup decision directly affected what appears on the occupancy grid.

### What worked
- The SLAM pipeline produced a usable occupancy-grid map from the real robot.
- The free-space corridor matching the L-route is visible as connected white cells.
- Some wall boundaries are clear enough to recognize against the temporary board / room walls.
- Desk regions appear as obstacle clusters, which matches LiDAR behavior at one scan height.
- Annotating the map (start, goal after right turn, good regions, problem areas, backpack gap-blocking) makes the result easier to grade and interpret.

### Annotated evidence
I created an annotated map for the group submission:

- File: `explore_annotated.png`
- Labels include:
  - **START** and **GOAL after RIGHT turn**
  - **GOOD:** free-space L corridor / clearer wall boundary
  - **PROBLEM:** desk/table-leg point clusters, clutter points, unknown/occlusion shadows
  - **Instructor tip:** backpacks used to block gaps
  - Cyan path arrow for the intended **forward → right** route

### What went wrong / map limitations
| Observation | Likely cause |
|---|---|
| Large grey/unknown regions outside the bright free-space area | Limited coverage: we focused on the L-route, not the whole classroom. |
| Fan-like grey streaks / shadows | Occlusion behind the board, desks, or backpacks until viewed from another angle. |
| Scattered black points near desks | Chair/table legs and small objects on one LiDAR scan plane. |
| Rough or incomplete edges in places | Sensor noise, longer-range returns, or scanning while turning. |
| Corridor needed backpacks to look “complete” | Without gap blockers, LiDAR saw openings instead of a continuous route boundary. |

We do not claim major doubled-wall drift from the available evidence, but incomplete coverage and occlusion clearly limited map completeness.

### My contribution
I was late to part of the hands-on mapping session, so my contribution focuses on analysis and documentation: reviewing the saved map against the physical L-route setup, improving annotation of good regions and problem areas (including the backpack gap-blocking tip from the instructor), and writing this reflection tied to the actual map evidence. This addresses the submission need for an annotated screenshot and map-quality analysis.

### What we would change next time
1. Keep the instructor’s backpack/gap-blocking idea, but also plan a fuller coverage pass after the first L-route.  
2. Drive toward unknown grey wedges so the LiDAR can see behind furniture.  
3. Drive slower and turn gently to improve scan matching.  
4. Clear temporary clutter that is not part of the intended boundary.  
5. Use clearer filenames for the assigned zone (for example `classroom_Lroute_zoneA`) instead of generic `explore`.  
6. Verify `/scan`, `/map`, and key TF frames before driving so setup issues are not mistaken for mapping errors.

### Takeaway
Project 4 showed that JetAuto SLAM can build and save a usable occupancy map, but map quality depends heavily on environment setup and driving strategy. Using backpacks to seal gaps (as the instructor suggested) helped create a clearer L-shaped corridor for forward-then-right motion. The resulting map captures local free space, walls, and desk obstacles well enough to be useful, yet remains incomplete because of limited coverage and occlusion. Better route planning, slower motion, and clearer annotation/documentation improve both the map and the submission.

---

## GenAI declaration
I used an AI coding assistant (Cursor) to help organize the assessment answers, refine map annotation labels, and draft this reflection from our group’s map files, setup photos, and project requirements. The mapping was performed by the group on the real JetAuto; I reviewed the saved map evidence and prepared the annotated map / reflection for submission.
