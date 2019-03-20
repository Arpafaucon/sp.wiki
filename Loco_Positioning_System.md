# Loco Positioning System

## Overview

The crazyflie can be extended with a LPS shield that enables them with a radio localisation setup.

The room must be equipped with 6-8 Loco anchors (=beacons), in the setup described at : https://www.bitcraze.io/getting-started-with-the-loco-positioning-system/. **The anchor ID are IMPORTANT**. 

## LIX Setup

We have 8 anchors, setup in TDoA. The resulting precision is on average:

- ~5 cm horizontally
- ~15cm vertically

That should suffice for basic control applications, but we ran into drone crashes when testing position orders or multi-drone setups.