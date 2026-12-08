---
layout: project
title: Mechanics of Materials Ansys
description: Actuator system analysis
worked with: Badia Syed (bs867)
image: /assets/images/ansys4.png

---
Worked with Badia Syed (bs867)

### Baseline Design

### Results


Hand Calculations

<p align="center">
  <img src="{{ '/assets/images/44982.jpg' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>


Base Design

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

1\. How do the FEM and hand calculated maximum normal stresses compare? If they
differ significantly, why?

The hand calculated max normal stress is consistently lower than the FEM maximum. This difference is significant because the drive’s stress connection at the attachment to the wrench was not used in hand calc but it was in the FEM. The hand calc is simply using the midline of the handle and simplifying the wrench to cantilever beam.

2\. How do the FEM and hand calculated displacements compare? If they differ, why?

The hand calculated max displacement is consistently lower than the FEM maximum. This difference is much closer compared to the difference with the normal stress because the hand calc is using a simplified model of a cantilever beam but the FEM considers the 3D real impacts to deflection. The connection to the wrench (.1 in) actually can deform while in our calculations you assume it is rigid.

### My Design

1\. CAD Design

<p align="center">
  <img src="{{ '/assets/images/cad_image.jpg' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

2\. Describe material used and its relevant mechanical properties.

Material: Titanium, Ti-6Al-4V

This is lightweight, low cost, machinable, and water corresion resistant

Young’s Modulus = 16.7e6 psi 

Poisson's Ratio = .36  

Tensile Strength = 152.5e3 psi

Fracture Toughness  = 82.8e3 psi sqrt(in)

Fatigue Strength = 97e3 psi 

Density = .16 lbs/in^3

3\. Diagram communicating how loads and boundary conditions were applied to your FEM model.

<p align="center">
  <img src="{{ '/assets/images/1.3.jpg' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>
<p align="center">
  <img src="{{ '/assets/images/1.2.jpg' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

4\. Contour plot of maximum normal stress from FEM
<p align="center">
  <img src="{{ '/assets/images/ansys3.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>


5\. Summarize results from FEM calculation showing maximum normal stress (anywhere)
and load point deflection

The FEM calculations shows the maximum normal stress at the right corner of the drive (68.994 ksi) while the other side is the minimum normal stress. This shows the max normal stress is experiencing tension while the other side is experiencing compression. For load point deflection, the is max is at the far end of the wrench while the beginning where the head is experiences almost 0 deflection. It deflects about 1.2123. It consistently deflects more the further away from the drive. 

<p align="center">
  <img src="{{ '/assets/images/ansys4.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

<p align="center">
  <img src="{{ '/assets/images/ansys5.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

6\. Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion
resistance of your design

Weight: .396 lbs 

Cost: $4.59 (11.6 USD/lb)

Recyclability: It is recyclable and disposable

Machinability: Moderately machinable

Corrosion: Excellent resistance to fresh water corrosion

### Reflection

1\. What other environmental, economic, safety or aesthetic factors would you consider in
a design that you were going to manufacture and sell?

It could create toxic gas when melting the raw materials to make the wrench. The manufacturing chain should be simple and efficient in order to be economic. Use machinery to deal with hot, toxic materials like polishing or coating so that humans will not suffer. It should have a ergonomic grip to allow more comfort and the shape shouldn’t be a rectangle but a filleted curved design so it takes less space and is more pleasing. 

2\. What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?

I would need to know how to acquire a large amount of Titanium 60Al-4V and what heavy duty machinery is needed to process it into the molds of the design. I need to know what the demand for this product is and who are experts in this industry that I can rely to assist me in this manufacturing set up. How to operate the machinery and set up a safe chain to manufacture? How laborious is the whole manufacturing cycle and how many employees are necessary to produce the wrenches? 

3\. Beyond Google searching and AI queries, and if your job depended on it, how would
you go about acquiring the requisite knowledge and skills and where might you find
needed information?

I would reach out to experts in the industries who have experience in the topic I am interested in. Alternatively, I would go to a library and look for textual resources that have the information I might need. 

4\. As you consider the above questions, why do you think that lifelong learning is es-
sential for engineers? How do you envision yourself approaching continuous learning
throughout your career?

I think lifelong learning is essential for engineers since the world is always changing and engineers must be able to attempt to technology, environment, society, etc. in order for products to still be useful for our world. I envision myself continuing my education after starting a career and growing in the industry where I can keep learning skills that will make me a better engineer. 
