# Pseudocode

The source stays private while the subject is running. This is the logic only.

## Calmer inspection behaviour (December 2026)

```
states: IDLE, LOOK, DRIVE, INSPECT, HOME, DONE

on a tree report:
    keep it only if it is not close to a tree already known

on start:  forget checked trees, go to LOOK
on stop:   cancel the current goal, go to IDLE

LOOK:
    wait a moment for the map to settle
    candidates = known trees that are unchecked and within range
    if there are candidates:
        target = the nearest one
        drive to a point just short of it, facing it        -> DRIVE
    else if anything was checked:
        drive back to the start                             -> HOME

DRIVE:
    arrived      -> INSPECT
    unreachable  -> mark as checked, skip it                -> LOOK

INSPECT:
    stand still long enough for the camera                  -> mark as checked, LOOK

HOME:
    goal finished -> report mission complete                -> DONE
```

## Finding trunks

```
for each cluster of neighbouring LiDAR points:
    reject if it has too few points, covers too small an angle,
              is too wide, has an implausible radius, or looks like a straight line
    place its centre on the map
    keep it only if no tree is already recorded nearby
```

## Colouring trees

```
for each tree within range and in view:
    take a narrow vertical strip of the image in its direction
    count green pixels and red pixels
    enough of either -> label with the larger count
    a tree once labelled red stays red
```
