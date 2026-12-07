# Project 4: JetAuto Mapping Reflection

**Name:** Cynthia Salazar  
**Course:** SDR520

## Assessment questions

**1. What is the purpose of mapping in autonomous robots?**

Mapping gives the robot a model of its surroundings. With a map, the robot can estimate where it is, plan a path to a goal, and avoid obstacles without someone driving it. Without one, it only knows what its sensors see in that moment.

**2. What map representation is commonly used in ROS mapping?**

A 2D occupancy grid. The space is divided into cells, and each cell is marked as free (white), occupied (black), or unknown (grey).

**3. How does RViz help during mapping?**

RViz shows the map while SLAM builds it, together with the live LaserScan and the robot's estimated position. During our run it let us see which parts of the L-shaped space were already mapped, which were still grey, and whether the laser points lined up with the walls. That is how we noticed the scan lines moving when the battery was low.

**4. What can affect map accuracy? How do chairs, tables, doors, and windows appear?**

Map accuracy depends on sensor noise and range, how fast and smoothly the robot moves, localization drift, reflective or transparent surfaces, people moving through the space, and in our case battery level. Chairs and tables appear as scattered black dots, because the 2D LiDAR scans a single horizontal plane and only hits the legs, not the seat or tabletop. Doors appear as a wall or an opening depending on whether they are closed or open when the robot passes. Windows can be missing or patchy, because the laser can pass through the glass or reflect off it.

**5. What role do robot sensors play in building the map?**

The LiDAR measures the distance to surrounding surfaces by timing how long the laser takes to bounce back. Odometry estimates how far the robot has moved and turned. SLAM combines both, matching each new scan against the map so far, to place the walls and obstacles in the right cells and keep track of the robot's position at the same time.

**6. What files are created when a map is saved, and what does each file do?**

Saving the map creates two files. `explore.pgm` is the image of the occupancy grid (384 x 800 cells). `explore.yaml` holds the metadata ROS needs to load that image as a map: the image filename, the resolution (0.025 m per pixel), the origin, and the thresholds that decide which pixels count as free or occupied.

## Reflection

### What our group did

We mapped an assigned area of the classroom with the JetAuto, using gmapping SLAM, keyboard teleoperation, and RViz to watch the map build. Instead of mapping the whole room, we built an L-shaped corridor, with a board standing in for one wall and backpacks filling the gaps. The route was to drive forward and then turn right. First we drove the robot manually through the route to build the map, and saved it as `explore.pgm` and `explore.yaml`. Then we ran the robot autonomously on that map, added an obstacle in its path, and it found a way around it. We also annotated a screenshot of the map.

### My role

I helped set up the connection to the robot and prepared the space for the L-shaped route. During the run, Liyyu drove the robot and I watched for safety, keeping the path clear and watching the robot so we could stop it if needed. While setting up, we took the scanner's position into account. The LiDAR sits low on the robot and scans one horizontal plane, so desk legs and open gaps would not read as a continuous wall. That is why we used backpacks to block the gaps, following the instructor's suggestion. While mapping, we watched RViz to make sure the map on the computer matched the real space at scale, so the corridor on screen had the same shape and size as the one we built. In the autonomous run, we added an obstacle inside the L, and the robot planned a path around it on its own without hitting it. I also helped record the video of the robot mapping.

### What worked

- gmapping built a map we could actually use on the real robot, and both map files saved without problems.
- The L-shaped free space shows up as one connected white region, and the board and backpacks show up as clear boundaries.
- The map was good enough for autonomous driving. When we added an obstacle, the robot detected it and planned a path around it without hitting it.
- RViz made it easy to compare the map with the real space while we drove.

### What went wrong and why

| What we saw | Likely cause |
|---|---|
| The red LaserScan lines kept shifting in RViz and did not stay aligned with the walls | We think it was the low battery. After charging the robot, the scan stayed more stable and the map was more precise. We did not test this separately, so it is our best explanation, not a confirmed cause. |
| Large grey areas around the corridor | Limited coverage. We only drove the L-route, so everything outside it stayed unknown. |
| Grey shadows behind the board, desks, and backpacks | Occlusion. The laser cannot see behind an object until the robot views it from another angle. |
| Scattered black dots near the desks | Chair and table legs, seen as separate points on one scan plane. |
| Rough or broken edges on some walls | Sensor noise at longer range, and scanning while the robot was turning. |

We did not see obvious doubled walls, so I cannot point to clear localization drift in the final map.

### What we could do better

1. **Start with a full battery.** The shifting scan lines were the clearest problem in our run, and charging helped. Next time I would check the battery before starting instead of finding out mid-run.
2. **Prepare the space even more carefully.** A cleaner, well-defined area made the biggest difference. Closing every gap at the LiDAR's height and removing loose objects would give the map clearer boundaries and make driving easier.
3. **Check topics and frames before driving.** We never ran these checks. Next time I would run `rostopic list` to see `/scan` publishing and look at the TF tree in RViz before moving the robot. That way, if something looks wrong on the map, we know it is not the setup.
4. **Drive slower and turn gently.** Smoother motion gives SLAM more overlap between scans, which keeps the map aligned.
5. **Cover more than the route.** After the L-route, drive toward the grey areas so the LiDAR can see behind obstacles.
6. **Use a clearer filename.** A name such as `classroom_Lroute` instead of `explore` would make it obvious which map is ours.

### Takeaway

What I learned from this project is that the map is only as good as the conditions around it. The robot only maps what it sees at its scanner height, so preparing the space with that in mind mattered as much as the driving. The battery also showed me that hardware state affects the result. The same setup gave a noticeably better map once the robot was charged. Seeing the robot use our map to go around an obstacle on its own showed me what the map is for: it is what lets the robot move without us.

## GenAI declaration

I used Claude Code to help organize this reflection.
