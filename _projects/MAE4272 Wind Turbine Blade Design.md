---
layout: project
title: MAE4272 Wind Turbine Blade Design
description: Class project
technologies: [Blade Element Momentum (BEM) Modeling, NeuralFoil, Wind Tunnel Testing, 3D Printing]
image_layout: wide
image: /assets/images/MAE4272_power_curves.png
---
## Executive Summary

We designed three blades for a fixed-speed, 7 inches radius wind turbine tested in the Big Blue wind tunnel, to maximize power averaged over a Weibull wind (k = 5, c = 5 m/s) within a 6 inches span, a 2000 rpm ceiling, a 2 inches axial envelope and the 35 mN·m rating of the B5Z magnetic particle brake.

A blade element momentum (BEM) model with airfoiltools.com polars, extended below Reynolds number 50,000 with NeuralFoil, set every dimension. We designed for the energy-weighted wind speed of 5.35 m/s, at 1400 rpm (tip-speed ratio λ = 4.87), which is 3% below the predicted power peak to keep a 1.55 margin on brake torque. Twist angle follows the Schmitz optimum minus a 5.5° angle of attack (31.3° to 2.2°). The symmetric NACA 0012 suits the operating Reynolds numbers of 17,000 to 34,000. A linear taper from 1.70 to 0.72 inches was designed based on brake torque with a safety factor of 1.5. The model predicted a peak power coefficient Cp = 0.31 and an expected power of 1.62 W.

We recorded 86 points in brake-current sweeps at six tunnel speeds from 4.48 to 5.83 m/s. The blade met every geometric and structural constraint but not its performance prediction. Peak Cp was 0.095 to 0.16, about half the prediction, and it occurred at λ = 6.06 to 6.8 rather than 4.87. Under the constant-torque brake the rotor stopped below λ ≈ 6.4 on average, so it never ran slower than 1560 rpm, and the maximum torque was 9.3 mN·m against 22.6 mN·m predicted. Expected power at a fixed 2000 rpm is 0.46 to 0.74 W, 28 to 46% of the prediction.

All three discrepancies point to an airfoil that stalls earlier and has a lower lift-to-drag ratio than the extrapolated low-Reynolds polars assumed, with unmodeled drivetrain friction as a secondary factor. A second iteration would redesign around the measured optimum (λ ≈ 6.7, about 1900 rpm at 5.35 m/s), widen the chord into the unused torque margin while respecting the brake's 2 W thermal rating, and calibrate the airfoil model against these data.

[Read the full report]({{ "/assets/MAE4272_Report.pdf" | relative_url }}) in PDF format.
