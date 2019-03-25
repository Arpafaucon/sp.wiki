# Mixed setup

In mixed setups, there is one real drone, and simulated ones. There is a `.launch` setup for 4 virtual drones, but the adjustments to three or less should be fairly straightforward.

> Setups with more than 4 virtual drones should use multiple `cf_handlers` (CRTP engine from `crazyflie_ros`). Refer to `sim_cf` documentation to see how to do that.

## Before

- Choose the desired number of drones. (in this tutorial, `num_drones`=5: 1 real and 4 virtual)
- Set that values in `sp_core/params/global.yaml` under `mate/num_drones_total`
- Check other parameters in the same file, especially `mate/flight_altitude` and all spin rates.
- If needed, change the map in `sp_core/launch/map.launch`
- Note the HW ID of the real drone. If HW address is `0xE7E7E7E70n`, then real_id=n

## Setup

All commands below must be issued in **separate** terminal tabs / panes / windows. 

```sh
# better to have it standalone
roscore

# SIMULATION SETUP
# ----------------
# gazebo server and plugins
roslaunch sp_mate servers.launch
# CRTP handlers
# rosrun crazyflie_gazebo run_cfs.sh <num_drones>
rosrun crazyflie_gazebo run_cfs.sh 4

# linking previous process and spawning models
# script will detect a valid URI for the drone if it exists
# If a valid UIR is found, press <ENTER> to proceed
rosrun sp_mate setup_mix14.sh n

# client (better to have it started last, in case any of the previous steps fails)
gzclient




# STACK SETUP
# -----------
# launch stack
roslaunch sp_core total.launch
# Visualisation with RVIZ
roslaunch sp_core rviz.launch
```

## Experimenting

### Manually

Refer to [the Simulation guide](Simulation_Experiment.md) for manual commands.

### Replicating demo

You can also replicate the demonstration scenario with:

```sh
rosrun sp_core demo_mix.bash
```

## Cleanup

First, land all drones by issuing:

```sh
rosservice call /sp/active_target 0
```

You can then send **SIGINT** (by pressing CTRL-C for example) to all running processes to make them exit gracefully.

> The `servers.launch` is often slow to terminate, due to the amount of objects and allocated memory to cleanup. If the exit phase takes too much time, ROS will automatically escalate to **SIGTERM**.
