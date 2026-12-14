---
layout: project
title: Wind Turbine Blade Design
description: MAE 4272 Team Design Project
technologies: [Autodesk Fusion, SLA 3D Printing, LabVIEW, Wind Tunnel Testing]
image: /assets/images/windski-tunnel.jpg
imagealt: Windski turbine blades mounted in the MAE 4272 wind tunnel
---
**Project Overview.** For MAE 4272 (Fluids and Heat Transfer Laboratory) at Cornell, my four person team, Windski, designed, 3D printed, and wind tunnel tested a three bladed small wind turbine rotor. The goal was to get as much mechanical power as possible within hard limits: a blade radius under 6 inches, less than 2 inches of axial projection so the blade clears the nacelle, a required hub attachment geometry, and a torque brake rated for 3.5 N·cm and 2 W of continuous heat dissipation.

**Design Process.** We chose the NACA 4412 airfoil for its reliable lift at low wind speeds and split the blade into ten stations along the span. At each station, we used the velocity triangle between the incoming wind and the local blade speed to set the pitch angle. This gave a twist that decreases smoothly from root to about 0° at the tip, paired with a slight chord taper, all targeting 1,000 RPM. The sections were lofted in Autodesk Fusion and checked against the radius (5.40 in) and axial projection (1.20 in) limits. Since we only had one set of blades, we ran conservative hand calculations before testing: the estimated root bending stress at 8 m/s was 0.159 MPa, far below the 55 MPa flexural strength of the Accura 25 SLA resin.

![Windski blade CAD]({{ "/assets/images/windski-cad.png" | relative_url }})
*Blade CAD in Autodesk Fusion: full span view (left) and root view showing the twist (right).*

**Testing Summary.** In the course wind tunnel, we stepped up the magnetic brake load at nominal wind speeds of 5, 6, and 7 m/s, sweeping the rotor from about 1,300 RPM down to stall while LabVIEW logged torque, RPM, and wind speed. From that data we calculated shaft power, power coefficient (Cp), and tip speed ratio (TSR), and compared the results to our predicted Cp of 0.075. The rotor peaked at **1.97 W at 6.85 m/s**, just under the brake's 2 W rating, and beat predicted power in three of four runs with a peak Cp of about 0.13. The biggest takeaway was that our 1,000 RPM design speed was only near optimal at 7 m/s, showing that performance depends on tip speed ratio rather than a fixed RPM. A second iteration would target a TSR of about 3 and use blade element momentum theory to set pitch and chord.

![Power vs RPM]({{ "/assets/images/windski-rpm-power.png" | relative_url }})
*Measured power vs RPM at each wind speed. Power rises sharply with wind speed and peaks near 900 RPM at 7 m/s.*

![Experimental vs theoretical power]({{ "/assets/images/windski-power-wind.png" | relative_url }})
*Maximum measured power for each run (red) against the predicted power at Cp = 0.075 (blue).*

**My Contribution.** I built the blade CAD in Autodesk Fusion, lofting the ten airfoil stations, modeling the hub attachment and group label, and verifying the radius and axial clearance before printing. I also wrote the results, discussion, and conclusion sections of our final report, analyzing the power, Cp, and TSR data and developing the recommendations for the next design iteration.
