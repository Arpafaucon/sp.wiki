# Captain

## Overview

The captain receives target objectives from `sp_admiral` and process them into concrete trajectories for each active drone.

![Captain Orders](img/rviz_captain2.gif)

The yellow lines are the trajectories.

## Internals

Internally, the `sp_captain` node features a multi-agent path planning algorithm based on RRT*. A path tree is built for each position-target pair.

After a given number of iterations, an optimisation pass selects a subset of the position-targets path such as:

- each drone position is in one trajectory
- each target is also involved only once
- the length of the longest of all position-target paths is minimal

![Multi-agent RRT Tree](img/multiRRT3.png)

Above image show the multi-tree expansion process.

- black cells represent occupied space
- red stars are starting points
- green stars are targets
- there are 3 trees (blue, green, yellow) expanding towards all targets