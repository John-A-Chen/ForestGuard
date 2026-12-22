# How ForestGuard works

![The robot](media/husky.png)

*Rendered from the robot description. The colours are chosen for the picture; in the simulator it is mostly black.*

![How the parts talk](media/system.svg)

## The robot
A Husky with a frame holding a 2D LiDAR (360 beams, 15 Hz), four RGB-D cameras (120 degrees, 3 Hz) and an IMU.

## Mapping and driving
An EKF blends odometry and the IMU, SLAM Toolbox builds the map and Nav2 plans and drives on it.

## Finding trees
1. The LiDAR scan is split into clusters. A cluster counts as a trunk if it has enough points, a
   plausible size and is not a straight line.
2. For each trunk, the camera counts green and red pixels in that direction (HSV). Red wraps around
   the hue scale, so it needs two ranges. A tree marked red stays red.

## The forest
Tree positions come from Poisson-disk sampling (`scripts/poisson_trees.py`) and are dropped onto the
terrain mesh. The world has 75 healthy and 15 dead trees.

## Behaviour
See [behaviour.md](behaviour.md) and [pseudocode.md](pseudocode.md).

## Known problems (from reading the code, December 2026)
- `camera_tree_mapper` defaults to a 69 degree lens, but the cameras are 120 degrees, and the launch
  file does not override it.
- Both `camera_tree_mapper` and `tree_colour_confirmer` appear to map bearing to image column mirrored
  (a tree on the left is looked for on the right). Not yet tested.
- Two mappers publish to the same tree topics, so trees are duplicated.
