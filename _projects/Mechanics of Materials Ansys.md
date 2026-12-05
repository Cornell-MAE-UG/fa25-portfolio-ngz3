---
layout: project
title: Mechanics of Materials Ansys
description: Actuator system analysis
technologies: [Goodnotes, Excel]
image: /assets/images/system.png

---

### Baseline Design

Results

1. Hand Calc
<p align="center">
  <img src="{{ '/assets/images/hand_calc.jpg' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>


2. Base Design

<p align="center">
  <img src="{{ '/assets/images/ansys1.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

<p align="center">
  <img src="{{ '/assets/images/ansys2.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

### Questions

1. How do the FEM and hand calculated maximum normal stresses compare? If they
differ significantly, why?

Nayana: The hand calculated max normal stress is consistently lower than the FEM maximum. This difference is significant because the drive’s stress connection at the attachment to the wrench was not used in hand calc but it was in the FEM. The hand calc is simply using the midline of the handle and simplifying the wrench to cantilever beam.

2. How do the FEM and hand calculated displacements compare? If they differ, why?

Nayana: The hand calculated max displacement is consistently lower than the FEM maximum. This difference is much closer compared to the difference with the normal stress because the hand calc is using a simplified model of a cantilever beam but the FEM considers the 3D real impacts to deflection. The connection to the wrench (.1 in) actually can deform while in our calculations you assume it is rigid.

### Your Design

1. CAD Design

<p align="center">
  <img src="{{ '/assets/images/cad_image.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

