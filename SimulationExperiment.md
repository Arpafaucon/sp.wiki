# Simulation-only setup

Setups with `num_drones` = 2,4 or 8 have helper scripts. Other numbers are supported, see launch files and to necessary adjustments.

> Setups with more than 4 drones should use multiple `cf_handlers` (CRTP engine from `crazyflie_ros`). Refer to `sim_cf` documentation to see how to do that.

> In the 8 drones setup, the simulator may not be stable enough with the defaults settings. 
> You can increase the `physics/iters` parameters in the appropriate gazebo .world file. See section below

## Before

- Choose the desired number of drones. (in this tutorial, `num_drones`=4)
- Check parameters file in `sp_core/params/global.yaml`

## Setup

### 4 drones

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
roslaunch sp_mate sim4_spawn.launch
# client (better to have it started last, in case any of the previous steps fails)
gzclient


# STACK SETUP
# -----------
# launch stack
roslaunch sp_core total.launch
# Visualisation with RVIZ
roslaunch sp_core rviz.launch
```

### 8 drones

All commands below must be issued in **separate** terminal tabs / panes / windows.
> Note: IP and ports given to `run_cfs.sh` must match the ones specified in `sim8_spawn.launch`.

```sh
# better to have it standalone
roscore

# SIMULATION SETUP
# ----------------
# gazebo server and plugins
roslaunch sp_mate servers.launch
# CRTP handlers
# rosrun crazyflie_gazebo run_cfs.sh <num_drones> <port> <ip addr> <first cf index>
# spawing 1 to 4 in handler 1
rosrun crazyflie_gazebo run_cfs.sh 4 19950 INADDR_ANY 1
# spawing 5 to 8 in handler 2
rosrun crazyflie_gazebo run_cfs.sh 4 19951 INADDR_ANY 5

# linking previous process and spawning models
roslaunch sp_mate sim8_spawn.launch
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

Following orders can be issued during the experiment:
```sh
# Request active drones
# ---------------------
# 'active' drones are the one flying, and participationg to the surveillance process
# rosservice call /sp/active_target <num_active>
rosservice call /sp/active_target 2

# Change state of a drone.
# ------------------------
# drone IDs range from 0 to `num_drones`-1
# States are:
# 1 = OK
# 2 = FAULTY
# rosservice call /sp/set_drone_state '{connected_id: <drone_id>, state: <state>}'
rosservice call /sp/set_drone_state '{connected_id: 1, state: 1}'

# Start optimisation process
# --------------------------
# The optimisation-trajectory-placement loop must be allowed to start by the following command
rosservice call /sp/start_admiral True
```

### Replicating demo

You can also replicate the demonstration scenario with:

```sh
rosrun sp_core demo.bash
```

If you read the script source, you will notice that it only makes use of the commands shown above.

## Cleanup

First, land all drones by issuing:
```sh
rosservice call /sp/active_target 0
```

You can then send **SIGINT** (by pressing CTRL-C for example) to all running processes to make them exit gracefully.

> The `servers.launch` is often slow to terminate, due to the amount of objects and allocated memory to cleanup. If the exit phase takes too much time, ROS will automatically escalate to **SIGTERM**.

## Troubleshooting

### Instable simulation

First of all, refer to `sim_cf` README. They give some advice on that matter: [`crazyflie_gazebo README](https://github.com/wuwushrek/sim_cf/tree/master/crazyflie_gazebo).

If there are too many drones to simulate, gazebo try to sacrifice precision to achieve real-time simulation.
You can adjust the `physics` tag of the world file to tune the physics integrator engine settings. The (humbly) suggested way is to increase the `physics/ode/solver/iters` tag, so that a better convergence is achieved.
This will decrease the real-time factor.

Below is an example of `basic.world` file in `crazyflie_gazebo`, modified so the 8-drone simulation will run on LIX computer.

```xml
<ode>
    <solver>
        <type>quick</type>
        <!-- increase the value below. It will have a big important on gazebo CPU usage, so proceed by steps -->
        <iters>100</iters>
        <sor>1.3</sor>
        <use_dynamic_moi_rescaling>0</use_dynamic_moi_rescaling>
    </solver>
    <constraints>
        <cfm>0</cfm>
        <erp>0.2</erp>
        <contact_max_correcting_vel>100</contact_max_correcting_vel>
        <contact_surface_layer>0.001</contact_surface_layer>
    </constraints>
</ode>
```