# ForestGuard

A simulated Husky robot that drives through a forest, maps it, and finds the trees. It was a team project for a robotics subject at UTS, using ROS 2 Humble and Ignition Gazebo.

![ForestGuard Husky](docs/media/husky.png)

**[How it works](docs/how-it-works.md)** · **[Behaviour, with video](docs/behaviour.md)** · **[Pseudocode](docs/pseudocode.md)** · **[My write-up](https://john-a-chen.github.io/projects/forestguard.html)**

## What you can run

**The full robot demo does not run from this repository.** The code that is marked in the subject has been replaced with pseudocode, so there is no launch file here. You can still open the forest and make your own.

### Open the forest

You need Ignition Gazebo Fortress.

```bash
git clone https://github.com/John-A-Chen/ForestGuard.git
cd ForestGuard
export IGN_GAZEBO_RESOURCE_PATH=$PWD/src/forestguard_sim/models
ign gazebo src/forestguard_sim/worlds/forest_trees.sdf
```

This shows the terrain and trees, without the robot.

### Make your own forest

The trees are not placed by hand. One script scatters them with even spacing, and another drops each one onto the ground.

```bash
pip install numpy scipy trimesh shapely rtree pycollada
python3 scripts/poisson_trees.py --n-good 25 --n-bad 3 --min-sep 3 --seed 1 --format csv > trees.csv
python3 scripts/daeheightmap.py --mesh src/forestguard_sim/models/forest_env/meshes/Environment1.dae --csv trees.csv > trees.sdf.inc
```

Paste the result into a copy of `forest_trees.sdf`, in place of the existing trees. Check the heights first: a tree that lands on top of a tall part of the mesh gets a height far above the others.

## Where things are

```text
docs/                         how it works, behaviour and pseudocode
scripts/                      tree placement
src/forestguard_sim/          world, robot model, maps and settings
src/forestguard_perception/   finding trees (pseudocode)
src/forestguard_behaviour/    mission (pseudocode)
src/forestguard_controller/   driving (pseudocode)
src/forestguard_localisation/ position (pseudocode)
src/forestguard_ui/           operator screen (pseudocode)
```

Settings for navigation, mapping, position and the mission are in `src/forestguard_sim/config/`.

## If you have the full version

These steps are for the team, with the private source in place.

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
ros2 launch forestguard_sim forestguardmission.launch.py rviz:=true ui:=true teleop:=true nav2:=true autonomy:=true
```

That one command starts the simulator, mapping, navigation, controller and operator screen.

| Control | What it does |
| --- | --- |
| Hold RB and use the left stick | Drive by hand. This always overrides the mission |
| D-pad up and down | Change speed |
| A | Next camera |
| Y | Colour tuning view |
| Start mission, on screen | Let the robot drive itself |

| Problem | Try |
| --- | --- |
| Missing packages | `rosdep install --from-paths src --ignore-src -r -y` |
| World or models not found | Set `IGN_GAZEBO_RESOURCE_PATH` as above |
| Controller does nothing | Check it shows up with `ls /dev/input/js*` |
| "Detected jump back in time" | Close any other running simulator |
| Window or graphics errors | `export QT_QPA_PLATFORM=xcb` |

## License

See [LICENSE](LICENSE) for the educational-use terms.
