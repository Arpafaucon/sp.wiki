# sp_admiral

## Overview

The `admiral` node is responsible for the long term-planification. 

To do so, the node updates an internal **score map** : a grid map in which each cell tracks the **interest score** of visiting the location: the more time since a drone last visited the area, the bigger the score to reap.

At a fixed rate, the node performs 