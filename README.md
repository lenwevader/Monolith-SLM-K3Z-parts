# SLM K3Z Parts for the Monolith Gantry

Remixed **SLM K3 Z parts** designed for improved compatibility with the **R1 Monolith Gantry**.

The files in this repository are based on the V5 [**SLM K3 parts**](https://github.com/MathematicalPotato/MP_DooKi3_SLM_Designs) by MathematicalPotato, with modifications to better integrate with the R1 **[Monolith Gantry](https://github.com/Monolith3D/Monolith_Gantry)** by CloakedWayne.

The design is also inspired by the K3Z implementation used on the [**Sapphire** 3D printer](https://github.com/ruiqimao/Sapphire) by ruiqimao.

> [!WARNING]  
> **These files are currently untested. Use them at your own risk**.  
> All warnings and disclaimers from the original repository still apply:  
> https://github.com/MathematicalPotato/MP_DooKi3_SLM_Designs


## Overview

Only two components were modified to accommodate the geometry and extrusion layout of the Monolith fixed gantry:

- Rear Maxwell Mount  
- Rear Idler

All other parts should be taken from the original SLM K3 repository.

## Modifications

### Rear Maxwell Mount

In the original design, the rear Maxwell mount sits on top of the bed extrusion, with the 8 mm dowel pin offset to the side.  
This configuration requires shifting the bed extrusion to center the dowel pin.

In this remixed version:

- The coupling is mounted on the side of the extrusion instead of on top.
- This allows the 8 mm dowel pin and extrusion to remain centered, eliminating the need to move the bed extrusion.

### Rear Idler

With the Monolith fixed gantry, the rear gantry extrusion is shifted backward.  
As a result, the slots of the vertical and gantry extrusions no longer align with the original idler mount.

The remixed rear idler includes the following adjustments:

- The top mounting hole is shifted slightly backward to align with the rear extrusion slot.
- The idler pin set-screw holes are moved to the bottom side, improving clearance with the front-facing belt.

> [!IMPORTANT]  
> **This repository only contains the modified rear parts**.  
>  
> You must still download and print the remaining Z-axis components from the original repository:  
> https://github.com/MathematicalPotato/MP_DooKi3_SLM_Designs

## Compatibility

Designed for:

- **SLM K3 Z system**
- **Monolith R1 Gantry**

Compatibility with other printer configurations has **not been tested**.

## Licensing

This project follows the **Annex Engineering License Agreement**.

See the full license here:  
https://github.com/Annex-Engineering/ANNEX-Engineering-License-Agreement

Original design credit belongs to the respective authors of the upstream projects.
