# Super-Projet - multi-agent zone surveillance

## Overview

`SP` is a personal project based on planning and controlling the motion of a team of surveillance drone over an area. 

It has been built using ROS, and tested both on full-simulation (Gazebo) environment as well as mixed simulation-reality ones.

Performance evaluation is made by monitoring the system response two faults in two phases:

- **static phase**: planning is inactive, no target orders are issued. 
  
  In this phase, a good-performing system should react to faults with a minimal amount of takeoffs/landings, and minimal changes in the allocation table
- **dynamic phase**: planning is active, drones are moving to targets.

  A good performing system should minimize takeoffs/landings, and trajectory changes. All operations should be performed without collisions between flying drones.

## Results

### Simulation-only

<!-- [![Simulation demo video](https://img.youtube.com/vi/HivgX3iqf3A/0.jpg)](https://youtu.be/HivgX3iqf3A) -->
[![Simulation demo video](https://img.youtube.com/vi/JajsKOvQKWU/0.jpg)](https://youtu.be/JajsKOvQKWU)

### Mixed Reality

The video is ready, and will be uploaded on March 25th.

<!-- https://youtu.be/4VLYeY9uJF8 -->
[![Mixed demo video](https://img.youtube.com/vi/4VLYeY9uJF8/0.jpg)](https://youtu.be/4VLYeY9uJF8)