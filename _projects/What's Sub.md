---
layout: project
title: "What's Sub"
image: /assets/images/sub.jpg
---

Worked with Badia Syed (bs867), Suri Skomra (sis39), Catherine Seo (cks96), and Ei Thiri Kyaw (et448)

### Topic of Interest: 6 DOF Autonomous Underwater Vehicle 

Abstract: For this project, we aim to investigate the dynamics and control of a six-degree-of-freedom autonomous underwater vehicle (AUV), with a particular focus on its yaw motion. We chose this project because AUVs are widely used for ocean exploration and provide an interesting application of system dynamics and control theory. We plan to develop a mathematical model of the vehicle’s yaw dynamics, analyze its open-loop behavior, and investigate feedback control strategies for stability and command following. Additionally, we aim to examine how external disturbances, such as ocean currents, affect the vehicle’s motion and evaluate how effectively the controller rejects these disturbances.

### List of MAE 3260 concepts or skills used in this group work:
We used modeling with ODEs, transfer functions, state space models, block diagrams, open loop systems, parameter estimation, steady state behavior analysis, frequency response, passive design, bode plots, feedback control law, command following, and disturbance rejection. 

Catherine: Acquired real time data, wrote introduction and estimated vehicle parameters

Ei: Wrote the equations of motion and explained relevant variables/assumptions and created the simulation. I learned that you can simplify a complex physical system into a mathematical model using reasonable assumptions and simulate its dynamic behavior.

Suri: Created state-space model and block diagram showing inputs, states, and outputs

Nayana: Drew bode plots and conducted an open-loop analysis to examine stability and other behaviors. I took away from the open loop analysis how the submarine lacks its own heading restoration so feedback control is required for accurate heading.

Badia: Created two feedback controllers (P and PD controllers) and found controller parameters for specific criteria

### Introduction

For a well-designed submarine, when the center of buoyancy (CoB) is above the center of gravity (CoG), the passive restoring torque in roll stabilizes the vehicle more easily even with less precise control. However, yaw has no passive hydrostatic restoring torque, so knowing the rotational inertia parameter is crucial to fine-tuning the submarine’s heading control.

Cornell University Autonomous Underwater Vehicle Project Team, from which we got data, uses a Linear Quadratic Regulator controller, and we used a PD-equivalent system to derive our ODE since LQR uses angular position as its feedback state. 

### Equations of Motion 

An autonomous underwater vehicle (AUV) operates with six degrees of freedom, consisting of three translational motions (surge, sway, and heave) and three rotational motions (roll, pitch, and yaw). For the purposes of this study, we focused on the yaw motion of the vehicle, which describes its rotation about the vertical axis. This allows us to simplify the dynamic model by isolating the forces and moments that contribute to changes in the vehicle's heading.
The primary forces and moments considered in the yaw motion of the AUV are:
Thruster-generated torque: The thrusters generate forces that act at a distance from the vehicle's center of mass. These forces produce a net moment about the vertical axis, allowing the vehicle to change its heading.
Hydrodynamic damping: As the vehicle rotates underwater, the surrounding fluid exerts resistive forces on its surfaces. These forces produce a moment that opposes the direction of rotation. For simplicity, this moment is modeled as being linearly proportional to angular velocity.
Rotational inertia: The moment of inertia of the vehicle determines its resistance to angular acceleration. A vehicle with a greater moment of inertia requires more torque to achieve the same angular acceleration.
Weight and buoyancy: Gravitational and buoyant forces act vertically through the center of gravity and center of buoyancy, respectively. Under the assumed operating conditions, these forces do not produce a moment about the vertical yaw axis.
External disturbances: Water currents and turbulence may introduce additional forces and moments. However, these disturbances are neglected in the simplified model.

<p align="center">
  <img src="{{ '/assets/images/ode.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

<p align="center">
  <img src="{{ '/assets/images/o1.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

<p align="center">
  <img src="{{ '/assets/images/o2.png' | relative_url }}"
       alt="ANSYS
        maximum normal stress contour"
       width="700">
</p>

<p align="center">
  <img src="{{ '/assets/images/o3.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

### Open Loop Analysis

<p align="center">
  <img src="{{ '/assets/images/openloop.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

This shows stability when not forced but not asymptotically stable
The rotational velocity will continue to decay when torque is no longer applied
A feedback loop is necessary to maintain stability and prevent the rotational velocity from decaying 

### Steady State Behavior
For constant unit torque input: T(s)=1/s

Heading response: θ(t)=0.07184t-0.06874(1-e^-1.045t)

as time heads to infinity: 
θ(t)=0.07184t-0.06874 which also heads to infinity
At steady state, θ̈  = zero:
I θ̈  +b θdot = tau(t)
0+b θdot ss= tau
Therefore,  θdot ss=tau/b

<p align="center">
  <img src="{{ '/assets/images/bod1.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>
<p align="center">
  <img src="{{ '/assets/images/bod2.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

G(s)= 1/ 113.32s^2+13.92s

G(s)= 1/ 113.92s(0.957s+1)

Tau OL=I/b = 13.32/13.92 = 0.957s

The open-loop system does not achieve a finite steady-state heading under a constant applied torque due to the presence of a pole at the origin. However, the angular velocity converges to a constant value as the hydrodynamic damping torque balances the applied torque. For a unit step torque input of 1 N·m, the predicted steady-state angular velocity is 0.07184 rad/s .

When the applied torque is removed, the angular velocity gradually decays to zero due to hydrodynamic damping. However, the submarine remains at its new heading rather than returning to its original orientation, since there is no passive restoring torque in the yaw direction.

This demonstrates that although the submarine exhibits natural rotational damping, it lacks inherent heading restoration. Feedback control is therefore necessary to maintain a desired heading and reject external disturbances.




### Open loop impulse response
Set T(s) = 1 Nms

(s)=1/Is^2+bs
(t)= 1/b (1-e)^-b/I *t

<p align="center">
  <img src="{{ '/assets/images/bod3.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

The submarine starts rotating due to the initial applied angular impulse. The damping starts to reduce its rotational velocity until eventually it is not rotating..
However, it settles at a different heading from its original heading.

<p align="center">
  <img src="{{ '/assets/images/bod4.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>
<p align="center">
  <img src="{{ '/assets/images/bod5.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>


### State Space
To model the submarine’s yaw motion, the following equation of motion was used: 
Iθ̈  +bθdot=tau(t)
Where  is the submarine’s yaw angle,  is its yaw rate and  is its yaw acceleration. I represents the submarine’s rotational inertia and b is the rotational damping coefficient and Iθ̈  +bθdot=tau(t) is the applied yaw torque. 
To put this equation into state-space form, two state variables were defined:
x1= θ and x2= θdot
The first state represents the submarine’s heading angle, and the second represents how fast the heading changes. The input is the applied torque (t) and the output in the heading angle, . 
Utilizing these state variables, the first state equation is:
x1dot=x2
Now rearranging the equation of motion for yaw acceleration gives the second state equation: 
x2dot = -b/I x2 + 1/I tau(t)
These equations can then be written in matrix form:

<p align="center">
  <img src="{{ '/assets/images/mat1.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

Because the output is the heading angle, y = x1, the output equation is as follows: 
<p align="center">
  <img src="{{ '/assets/images/mat1.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>



This model shows how the applied torque affects the submarine's yaw rate and, in turn, its heading angle. The damping term opposes the yaw rate, while the inertia determines how strongly the submarine accelerates in response to torque. 

### Closed Loop- Feedback Controllers

Proportional (P) Controller
To control our heading, we need some type of feedback controller. We began with using a simpler P-controller. Error is defined as e(t)=r(t) - θ(t). The proportional controller produces a control signal defined as u(t)=Kpe(t). Setting this equal to our equation of motion, Idθ2/dt2+b dθ/dt=u(t), and using Laplace transformations, the closed loop transfer function is GCL(s)=KP/Is^2+bs+KP. When compared the standard second order transfer function, we get that wn=squareroot(Kp/I) and zeta =b/2squareroot(IKp) . The transfer function for the control effort, GU(s)=U(s)/ θref(s) =K(Is^2+bs)/Is^2+bs+KP and umax=Kp( θref- θ(0)), since  θ(0)=0, then umax=K θpref.  

<p align="center">
  <img src="{{ '/assets/images/flow.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

I experimented with different values of KP  to achieve a rise time, tr less than or equal to 0.75 s, with θref=1 rad. I was able to achieve this with  KP greater than or equal to 42. The steady state error was 0. But, it’s important to note that the percentage max overshoot was 38.0118% at KP = 42, which of course only increases as we increase KP and the system becomes more unstable. Additionally the settling time is ts=7.5716 s at KP = 42.

<p align="center">
  <img src="{{ '/assets/images/up1.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>
<p align="center">
  <img src="{{ '/assets/images/up2.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

### Proportional-Derivative (PD) Controller

<p align="center">
  <img src="{{ '/assets/images/tired.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>


I used ChatGPT to make MATLAB code for the PD controller. Adding a derivative controller will reduce overshoot but it also increases rise time. So, my new criteria is tr less than or equal to 1s and % MO less that or equal to 10%. I used the same reference input of 1 radian. I tried to keep my KP=42 which is the boundary I found in the last question but this was difficult with the criteria I wanted to achieve. I found that KP=47 and KD=17 worked well to achieve both goals. If I wanted 0% overshoot while keeping KP=42, I needed a minimum value of KD=31. 

<p align="center">
  <img src="{{ '/assets/images/blop1.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>

<p align="center">
  <img src="{{ '/assets/images/blop2.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>
<p align="center">
  <img src="{{ '/assets/images/blop3.png' | relative_url }}"
       alt="ANSYS maximum normal stress contour"
       width="700">
</p>
Overall, the PD-controller works much better than just the P-controller alone because the PD controller finds a good balance between the percent overshoot, the settling time, and rise time. We would need a bit more specific information to limit the max control effort and that may help us figure out if we should further look into a proportional-integral controller or proportional-integral-derivative controller. 	

### Conclusion

This case study explores the active submarine system’s ability to control heading underwater. We analyzed real data to develop estimate parameters that models the yaw dynamics and control performance 
We used seven frequencies from sinusoidal inputs to develop the magnitude and phase responses for accuracy heading response. The effective rotational inertia and hydrodynamic damping coefficient were estimated to be 13.32 kg·m² and 13.92 N·m·s/rad, respectively. The open-loop analysis shows that the system is marginally stable for natural response. The time constant was calculated to be 0.957 seconds.
The Bode plot showed increasing magnitude amplification and phase lag for higher frequencies, making the heading less accurate. We then explored adding a P-controller and PD-controller to make the heading more accurate. We made constraints on the rise time and overshoot to decide the value of the controller constants. We found that the PD controller worked better than the P-controller to balance both the rise time and max overshoot. In the future, we could also explore a PID controller to see if we can optimize the system more. Overall, this analysis builds a foundation for future controller adjustments and improvements in the submarine's heading stability and tracking accuracy.
