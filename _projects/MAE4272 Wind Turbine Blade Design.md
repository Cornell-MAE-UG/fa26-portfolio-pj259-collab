---
layout: project
title: MAE4272 Wind Turbine Blade Design
description: Class project
technologies: [Blade Element Momentum (BEM) Modeling, NeuralFoil, Wind Tunnel Testing, 3D Printing]
image_layout: wide
image: /assets/images/MAE4272_power_curves.png
---
*Figure 1: Measured power curves at six wind speeds. Stars mark peak power and its tip-speed ratio (λ).*

## Project Overview

For MAE 4272 (Fluids & Heat Transfer Laboratory), our team was asked to design the three blades of a small fixed-speed wind turbine and prove the design in Cornell's Big Blue wind tunnel. The goal was to produce as much power as possible, averaged over a realistic spread of wind speeds (a Weibull distribution centered near 5 m/s). The challenge mirrors real small-turbine design: the blades had to fit a 6-inch span and a 2-inch clearance envelope, spin no faster than 2000 rpm, stay within the 35 mN·m torque rating of the test brake, and survive as 3D-printed resin parts.

## Design Process

We built a blade element momentum (BEM) model to predict power for any blade shape, using published airfoil data extended to our low operating Reynolds numbers (17,000 to 34,000) with NeuralFoil. Three decisions defined the blade. We chose a symmetric NACA 0012 airfoil for stiffness and predictable behavior. We twisted the blade from 31.3° at the root to 2.2° at the tip so every section meets the wind at its best angle. We used a linear chord taper from 1.70 to 0.72 inches, sized to keep a 1.5 safety factor on brake torque. We designed for 1400 rpm at the energy-weighted wind speed of 5.35 m/s, where the model predicted a peak power coefficient of 0.31 and an expected power of 1.62 W.

![CAD model of the blade]({{ "/assets/images/MAE4272_blade_cad.png" | relative_url }}){: style="width:100%; border-radius:8px;"}

*Figure 2: CAD model of the final blade. Top: side view of the 6.00 in span with the linear chord taper. Bottom: view along the blade showing the twist from root to tip.*

## Testing Summary

We printed the blades in Accura 25 resin and ran brake-load sweeps at six tunnel speeds from 4.5 to 5.75 m/s, recording 86 data points of rotation rate, wind speed, torque and power. The blades met every geometric and structural requirement, but power fell short: the measured peak power coefficient was 0.095 to 0.16, about half the prediction, and peak power occurred at a higher tip-speed ratio (about 6.1 to 6.8) than the 4.87 we designed for. The data pointed to the cause: at these very low Reynolds numbers the real airfoil stalls earlier and produces less lift for its drag than the extrapolated airfoil data assumed. From this we laid out a second iteration: redesign around the measured optimum, widen the chord, reduce the pitch angles, and calibrate the model with our own test data.

![Weibull wind distribution]({{ "/assets/images/MAE4272_weibull.png" | relative_url }}){: style="width:100%; border-radius:8px;"}

*Figure 3: The Weibull wind distribution used to weight the design, showing how often the wind exceeds 4.3 m/s.*

## My Contribution

This was a three-person team project. I carried out the calculations that set the blade's dimensions, worked with my teammates to develop the wind tunnel testing protocol, and contributed throughout to analyzing the test data and results.

[Read the full report]({{ "/assets/MAE4272_Report.pdf" | relative_url }}) in PDF format.
