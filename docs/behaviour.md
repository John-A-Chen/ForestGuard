# Calmer autonomy (December 2026)

The old behaviour zoomed about. This one goes to one tree at a time, stops and looks.

![Mission with the robot's four cameras](media/forest-mission.gif)

*Top: a follow camera. Bottom: what the robot's left, front, right and rear cameras see. 4x speed.*

![State diagram](media/behaviour.svg)

After inspecting a tree it looks again for the next nearest unchecked one. A tree that cannot be
reached is skipped. Speed is limited to 0.5 m/s.

![Operator screen](media/ui.jpg)

## Result
17 inspections in about four minutes of simulated time, in one recorded run.

## What was wrong with tree detection
A LiDAR only sees the front of a trunk, which looks like a shallow arc. The mapper only accepted
fairly round shapes, so it rejected every trunk.

## Not solved
- Two mappers both report trees, so there are many duplicates, and some stops may be the same tree.
- The side cameras are partly blocked by the robot's own body.
- Run in simulation only.
