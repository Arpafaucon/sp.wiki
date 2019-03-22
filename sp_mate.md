# Mate node 

The `sp_mate` node has actually two roles :

- maintainance of the allocation table 
- low-lev control of the drones

## Allocation

The allocation is the process of selecting, among the available drones, the ones to take off and map to active identifiers.If the user is requiring N active drones, the mate has to take off or land drones if needed.

It has to provide at each timestep:

- the number of currently active drones (needed by `sp_admiral`, then `captain` for the target optimisation and path planning)
- the current `active_id`<->`connected_id` mapping
- the states and modes of each connected drones


To do so, the node updates a state machine for each drone, that is then used to build the allocation table

![Mode & State Machine for a drone](img/mate_allocation.png)


## Control

The control node is in charge of guiding active drones along their path. The node is also detecting collisions risks, and implementing safety procedures to avoid them.

![Mate control animation](img/rviz_control.gif)

On the image above, there are three visible dots for each drone. These are markers published by the control nodes to report its state.

- the large dot "following" the pose arrow is the drone position the control node got
- the other large dot is the next waypoint location
- the smaller dot is the target actually send to the drone. It may not be exactly the waypoint if this one is too far away

> The smaller dot is always in the same direction from the drone as the next waypoint, but can be closer if needed. 
>
> In the position-based order system we use, giving too far a target (without a sufficient delay) to a Crazyflie result in overshoots and instability. 

### Collision detection and avoidance

#### Overview
The current collision detection and resolution system is a slight improvement upon the basic "too near- must stop" paradigm. The objective was to allow most of the conflict to be resolved automactically. 

To do so, we introduce a notion of **mission priority**. In the case of a collision menace, lesser priority drones should stop and let the path clear.

#### Example

![Collision example](img/control.png)

We suppose here that the drones `#1`, `#2`, `#3` (current positions in red) have missions of decreasing priority : `P1 > P2 > P3`.
Arrows show the path to the next waypoints (in green).
Rounded rectangles show the safety area around each path.

Then:

- `#1` is prioritary, and will follow its path
- `#2` is menacing to collide with `#1`. It will stop for now, and will move again when `#1` leave `#2`'s safety area
- `#3` can move freely as nothing is in its safety area

### Remarks

This procedure **is far from perfect**, and could be improved a lot. See for example this article: [Trajectory Planning for Quadrotors Swarms](http://act.usc.edu/publications/Hoenig_TRO2018.pdf).

Two drones will be blocked if they near each other from opposite directions. The way path are computed in `captain` node (minimize travel distance) makes however this scenario unlikely.

It has a form of elegance, as it could be implemented in decentralized system: to take a decision, one drone only needs its own path and the positions of other drones.