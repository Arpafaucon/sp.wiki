# Loco Positioning System

## Overview

The crazyflie can be extended with a LPS shield that enables them with a radio localisation setup.

The room must be equipped with 6-8 Loco anchors (=beacons), in the setup described at : https://www.bitcraze.io/getting-started-with-the-loco-positioning-system/. 

**The anchor ID are IMPORTANT**. 

## LIX Setup

The flying area covered by the nodes is 7.3 x 2.8 x 2.8m.

We have 8 anchors, setup in TDoA. The resulting precision is on average:

- ~5 cm horizontally
- ~15cm vertically

That is enough for basic control applications, but we ran into drone crashes when testing position orders in multi-drone setups.

We observed that the vertical precision quickly degrades when the drones leave the center of the flying zone.

## TDoA

The Time Difference on Arrival protocol is implement on Crazyflie localisation decks. It compares the transmission delays between the drone and the LPS nodes, to determine a position estimation. 

![TDOA](img/tdoa.png)