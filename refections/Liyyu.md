# Project 4 Reflection: JetAuto Mapping

## What worked
- We mapped with gmapping SLAM on the JetAuto (RPLIDAR A1) using the `teleop_key_control` node (W/A/S/D) and monitored the map live in RViz.
- Walls the robot faced directly came out as sharp, continuous black lines, and the floor in front of it was filled in as one connected free-space region. Flat, solid walls give strong LiDAR returns.
- RViz showed the live LaserScan (red) over the growing occupancy grid, so we could see which cells were free, occupied, or still unknown.
- We saved the map with the Save Map button, which wrote `explore.pgm` and `explore.yaml` to `jetauto_slam/maps` (384 x 800 cells at 0.025 m/pixel). We opened the `.pgm` afterwards to confirm it saved.

## What went wrong and why
| Observation on the map | Likely cause |
|---|---|
| The saved `.pgm` shows only a small fan-shaped white region on a mostly grey canvas | Limited coverage. The robot stayed in one area, near the same wall, for long stretches instead of travelling through the whole zone, so most of the zone is still "unknown". |
| Long diagonal grey streaks behind furniture and across the floor | Occlusion. The beam cannot see past an obstacle, so the cells behind it stay unknown until the robot views them from another angle. |
| Scattered isolated black points and small clusters on the open floor | Chair and table legs and other small objects. A 2D LiDAR scans one horizontal plane, so it sees legs as separate points and misses tabletops and seats. |
| A speckled, patchy area with radial spokes late in the run, where laser points appear as dotted arcs | Sparse returns at long range and shallow angles while the robot was turning, so cells there were only partly resolved. |
| Rough edges on some wall segments | Sensor noise at distance, plus scanning while rotating. |

We did not see obvious doubled or shifted walls in the recording, so we have no clear evidence of drift. We are not claiming there was none.

## What we would change next time
1. **Cover the whole zone.** Plan the route first: one pass along the walls, then lanes across the interior, so the map fills in beyond one corner.
2. **Look into the grey shadows.** Drive toward each unknown wedge so the LiDAR sees behind furniture.
3. **Drive slower and turn gently.** Short, low-speed key taps reduce motion blur between scans and help scan matching stay aligned.
4. **Clear the zone first.** Push chairs in and remove loose objects and people, so the map shows the room and not temporary clutter.
5. **Name files for the zone.** `explore` is generic and the maps folder already holds `map_01`, `map_07`, and `room_map`. A name like `classroom_zoneA` makes it clear which file is ours.
6. **Verify before driving.** Check `/scan` and the `map`, `odom`, and `base_footprint` frames, so a setup fault is not mistaken for a mapping error.
7. **Reduce RViz load.** RViz ran at roughly 14-28 fps over NoMachine. Fewer open displays, or running RViz locally, would make monitoring smoother.

## Takeaway
The SLAM pipeline worked: it produced a valid occupancy grid and saved correct `.pgm` and `.yaml` files. The main limit was our driving. We covered only part of the zone, so the map is incomplete, and furniture and occlusion left gaps. A planned route, slower turns, and a cleared room would improve it most.
