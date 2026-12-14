---
layout: project
title: Wind Turbine Design
description: Blade Design and Analysis of a Wind Turbine
technologies: Python, CAD, Analytical Skills
image: /assets/images/PowerCurve.png
---

As an end of the semester project for Fluids and Heat Transfer my team and I designed, built, and tested a small wind turbine blade for the Big Blue wind tunnel, aiming to maximize power while keeping the blade structurally sound and working within the test equipment’s limits. I developed the blade geometry using an aerodynamic calculation software and modeled it in Fusion 360. The design was intended for wind speeds from 2.65 to 6.65 m/s, with a mean speed of 4.65 m/s. After the model was complete we 3D printed several blades, and installed them on the motor to begin testing.

We tested the turbine at 2.65, 4.65, and 5.65 m/s. It reached a maximum measured power of 1.077 W and a power coefficient of 0.212, while staying within the brake’s heat and torque limits. The blade remained intact throughout testing, although the turbine exceeded the specified 2,000 RPM limit during higher wind speeds. Overall, the practical testing verified that our design is suited for operation around the mean wind speed provided, although small changes could be made if we continued our design now that we have experimental data.

The final blade converted wind energy more efficiently than the Lab 4 optimized blade, though it relied more heavily on rotational speed than intended. Our power curve, which shows power in Watts as a function of rotational speed, is shown above. For a future iteration, I would prioritize producing more torque at lower speeds and build the apparatus limits directly into the aerodynamic optimization. This project gave me experience connecting theoretical design with experimental results and collaborating across different stages of an engineering project.


[Download my report]({{ "/assets/FluidsAndHeatTransferReport.pdf" | relative_url }}) in PDF format here for information on our design assumptions, optimization software, and further analysis of test results.