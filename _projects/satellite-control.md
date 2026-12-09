---
layout: project
title: Geosynchronous Satellite Dynamics and Attitude Control
description: Planar satellite dynamics, reference attitude, PI/PID control, and dominant-pole placement.
technologies: [System Dynamics, Feedback Control, State-Space Modeling, Pole Placement]
image: /assets/images/satellite-control/planar-tracking.png
---

**Project team:** Rishabh Dholakia, Wasif Atcha, Ahmed Arif, Harrison Cai

## Abstract

System Dynamics allows us to analyze the control of various systems. Satellites are one such system, which require control systems in order to maintain attitude, altitude, and velocity. We can use such a system to theoretically track Jensen Huang on the Earth so long as he walks on the 2D line seen by our geosynchronous (equatorial) orbit and our planar assumptions. We will analyze increasingly complex control systems of the satellite, starting with velocity control, attitude control, and then ground tracking. Closed-feedback systems are essential for satellites because of the presence of external disturbances, including radiation, atmospheric drag, and perturbations in altitude.

**MAE 3260 concepts and skills used:**

- ODE modeling from force and moment balances (translation and rotation)
- Laplace transforms and transfer functions
- Block diagrams with disturbance inputs
- PI and PID control, including internal feedback
- Steady-state error and disturbance rejection
- Second-order response metrics (overshoot, settling time, etc.)
- Pole placement and dominant-pole approximation
- State-space representation

## 1. System Overview and Mathematical Model

This system is a satellite in orbit where the goal is to track a person on Earth. We choose to have the satellite in geosynchronous orbit, meaning a point (said person's house) is always right under the satellite. We want the satellite to point towards some reference angle (which is calculated from the position on Earth). We need to control our angle response to point in the right direction, and our velocity to stay in the same geosynchronous orbit.

We make some assumptions for our formulation:

- Circular orbit at $$h=35{,}786\ \mathrm{km}$$
- The translational and rotational velocities are decoupled
- 2D single-axis rotation

<figure style="margin: 1.5rem auto; max-width: 420px; text-align: center;">
  <img src="{{ '/assets/images/satellite-control/planar-tracking.png' | relative_url }}" alt="Planar satellite tracking model" style="display: block; width: 100%; height: auto; margin: 0 auto;" />
  <figcaption style="font-size: 0.85rem; margin-top: 0.5rem;"><em>Figure 1. Two-dimensional satellite tracking model.</em></figcaption>
</figure>

### 1.1. Relevant Parameters

| Parameter | Description |
|---|---|
| $$h$$ | Geosynchronous altitude above Earth's surface (35,786 km) |
| $$R_E$$ | Earth radius (6,371 km) |
| $$r$$ | Orbit radius, $$R_E+h$$ (42,164 km) |
| $$v_{\mathrm{ref}}$$ | Necessary velocity to stay in geosynchronous orbit (3.075 km/s) |
| $$\theta$$ | Angle of satellite |
| $$\theta_{\mathrm{ref}}$$ | Angle corresponding to target |
| $$\theta_e$$ | Difference/error in angle between satellite and target |
| $$m$$ | Satellite mass |
| $$J$$ | Moment of inertia about the pointing axis |
| $$J_w$$ | Wheel inertia |
| $$F_d$$ | Disturbance force applied on satellite |
| $$\tau_d$$ | Disturbance torque applied on satellite |

### 1.2. Models (Open Loop)

Using basic force and moment balances with Newton's second law, we formulate the open-loop ODEs for both the translational velocity and angular position:

**Translation**

$$
m\dot v=F+F_d
$$

**Rotation**

$$
J\ddot\theta=-J_w\dot\omega_w+\tau_d
$$

### 1.3. Models (Closed Loop)

For translation, we pick a PI control. We add integral control to remove the steady-state error, since it is important for us to be mostly at our reference velocity so we stay in geosynchronous orbit. We don't add derivative control because our velocity is a first-order system so there's no overshoot to damp.

$$
m\dot v=K_{Iv}\int_0^t(v_{\mathrm{ref}}-v)\,dt+K_{pv}(v_{\mathrm{ref}}-v)+F_d
$$

For rotation, we pick a PID control. We need the integral control to remove the steady-state error that would be induced by the disturbances. We also need derivative control because this is a second-order system, and so we need $$K_d$$ to induce damping and prevent large overshoot and forever unstable oscillations.

## 2. Determining Reference Values and Justification of Internal Feedback Control

The design of our closed-loop control system largely depends on the operational requirements of our satellite. Our satellite is designed for Earth surface tracking from a geosynchronous orbit. This simplifies velocity control in our two-dimensional model, as the reference orbital velocity remains constant at approximately 3.07 km/s. As established in the governing equations, we utilize proportional-integral (PI) control for orbital velocity regulation in the presence of external disturbances.

Unlike the orbital velocity reference, the attitude reference is not necessarily constant and can vary with time as the observation target moves along Earth's surface. Determining the reference attitude is therefore a guidance problem rather than a control problem. The desired attitude is supplied by a separate guidance subsystem that utilizes available positional information, while onboard sensors provide measurements for estimating the satellite's actual attitude and angular velocity.

For the purposes of designing our feedback control system, we assume that both the satellite's orbital position and the position of the observation target on Earth's surface are known. We utilize the Earth Surface Tracking attitude reference mode described by Pereira and Fialho [1, Sec. IV-B] to determine the desired satellite orientation relative to the observation target. Since our two-dimensional model restricts motion to the equatorial plane, only the relative longitude of the observation target is required, allowing us to determine the reference attitude using simple trigonometric relationships.

<figure style="margin: 1.5rem auto; max-width: 460px; text-align: center;">
  <img src="{{ '/assets/images/satellite-control/reference-attitude.png' | relative_url }}" alt="Reference attitude geometry" style="display: block; width: 100%; height: auto; margin: 0 auto;" />
  <figcaption style="font-size: 0.85rem; margin-top: 0.5rem;"><em>Figure 2. Reference attitude geometry.</em></figcaption>
</figure>

$$
R_E=6378\ \mathrm{km},\qquad R_s=42164\ \mathrm{km}
$$

$$
\tan\theta_r=\frac{R_E\sin\beta}{R_s-R_E\cos\beta}
$$

$$
\theta_r=\operatorname{atan2}(R_E\sin\beta,\ R_s-R_E\cos\beta)
$$

We implement proportional-integral-derivative (PID) control with internal feedback for attitude regulation and conventional PI control for orbital velocity regulation. For the PID controller, the internal feedback formulation applies proportional and derivative control directly to the system outputs and their derivatives, while integral control acts on the accumulated tracking error.

The primary motivation for incorporating internal feedback for attitude control is to eliminate finite zeros from the reference-to-output transfer functions of both subsystems without altering their characteristic equations. Since zeros can significantly influence transient response characteristics, their elimination allows for more accurate predictions of settling time and overshoot based on pole locations. This facilitates controller design through dominant pole placement, particularly for the third-order closed-loop attitude subsystem, which can be approximated as a second-order system through appropriate placement of its non-dominant pole. Internal feedback also avoids abrupt proportional and derivative control responses to sudden changes in the reference attitude.

Although PID control is commonly employed in regulation problems involving fixed reference values, it can also be implemented for time-varying references, provided that the reference changes sufficiently slowly relative to the dominant time constant of the closed-loop system. Given the large orbital altitude of a geosynchronous satellite, we assume that the motion of the observation target produces relatively slow variations in the desired attitude. Under this assumption, fixed-gain PID control with internal feedback is considered appropriate for our preliminary model. However, its tracking performance must be verified through numerical simulation, as eliminating finite zeros does not inherently improve time-varying reference tracking. More advanced tracking techniques may be considered for demanding tracking requirements but are beyond the scope of this course.

## 3. State-Space Representation

The governing equations of motion and previously defined feedback control laws are combined into a closed-loop state-space representation. The original physical system consists of three states corresponding to angular position, angular velocity, and orbital velocity. The implementation of integral control in both subsystems introduces two additional states representing the accumulated attitude and velocity tracking errors, resulting in a fifth-order closed-loop system.

The distinction between internal feedback for attitude control and conventional PI control for orbital velocity is reflected in the structure of the state-space matrices. The proportional and derivative feedback terms are incorporated into the state matrix. While the reference attitude influences the system exclusively through its integral state, the reference velocity influences the system through both proportional and integral control, introducing an additional nonzero entry in the input matrix. External disturbance forces and torques enter through the translational and rotational equations of motion, respectively.

Under the assumptions of planar motion, constant satellite mass and moment of inertia, and a fixed orbital radius, the rotational and translational dynamics are modeled independently. Although the reference attitude may vary with time, the governing state-space matrices remain constant, allowing the system to be classified as linear time-invariant (LTI).

The state-space representation allows for the analysis of closed-loop stability, reference tracking, disturbance rejection, and transient response. Furthermore, the decoupled structure of the system allows the controller gains for each subsystem to be determined independently through pole placement. The elimination of finite zeros through internal feedback further simplifies this design process by allowing the reference-to-output transient response to be characterized primarily by the closed-loop pole locations.

$$
J\ddot\theta=\tau_c+\tau_d=-K_p\theta-K_d\dot\theta+K_I\int_0^t(\theta_r-\theta)\,dt+\tau_d
$$

$$
m\dot v=F_c+F_d=K_{pv}(v_r-v)+K_{Iv}\int_0^t(v_r-v)\,dt+F_d
$$

$$
\mathbf{x}=\begin{bmatrix}\theta\\\dot\theta\\\int_0^t(\theta_r-\theta)\,dt\\v\\\int_0^t(v_r-v)\,dt\end{bmatrix},\quad
\mathbf{u}=\begin{bmatrix}\theta_r\\\dot\theta_r\\\tau_d\\v_r\\F_d\end{bmatrix},\quad
\mathbf{y}=\begin{bmatrix}\theta\\v\end{bmatrix}
$$

$$
\dot{\mathbf{x}}=A\mathbf{x}+B\mathbf{u},\qquad \mathbf{y}=C\mathbf{x}+D\mathbf{u}
$$

$$
A=\begin{bmatrix}
0&1&0&0&0\\
-\frac{K_p}{J}&-\frac{K_d}{J}&\frac{K_I}{J}&0&0\\
-1&0&0&0&0\\
0&0&0&-\frac{K_{pv}}{m}&\frac{K_{Iv}}{m}\\
0&0&0&-1&0
\end{bmatrix}
$$

$$
B=\begin{bmatrix}
0&0&0&0&0\\
0&0&\frac{1}{J}&0&0\\
1&0&0&0&0\\
0&0&0&\frac{K_{pv}}{m}&\frac{1}{m}\\
0&0&0&1&0
\end{bmatrix}
$$

$$
C=\begin{bmatrix}1&0&0&0&0\\0&0&0&1&0\end{bmatrix}
$$

$$
D=\begin{bmatrix}0&0&0&0&0\\0&0&0&0&0\end{bmatrix}
$$

## 4. Vehicle Dynamics and Satellite Disturbance

Satellite dynamics is rather complex, as three dimensions requires a lot of bookkeeping and equations. Since we make a 2D assumption for our satellite dynamics, the ODEs can be vastly simplified.

To begin, we first define our reference frame. In "Attitude Determination and Control System Simulation for Low Earth Orbit CubeSats" by Vinícius Álvares Pereira and Fabio de Oliveira Fialho, we take the Earth surface tracking reference frame, which the authors argue is the optimal reference frame to use for a satellite that is tracking objects (or in our case, a human) on the Earth's surface. It is illustrated as follows from the paper:

<figure style="margin: 1.5rem auto; max-width: 360px; text-align: center;">
  <img src="{{ '/assets/images/satellite-control/earth-reference-frame.png' | relative_url }}" alt="Earth surface tracking reference frame from Pereira and Fialho" style="display: block; width: 100%; height: auto; margin: 0 auto;" />
  <figcaption style="font-size: 0.85rem; margin-top: 0.5rem;"><em>Figure 3. Earth's surface tracking reference (Figure 9 in [1]).</em></figcaption>
</figure>

We take the XY plane as the plane in which our satellite orbits the Earth in geosynchronous orbit. We then apply the Euler equations in 3 dimensions to this reference frame:

$$
\begin{aligned}
T_x&=J_x\dot\omega_x+\omega_y\omega_z(J_z-J_y)\\
T_y&=J_y\dot\omega_y+\omega_z\omega_x(J_x-J_z)\\
T_z&=J_z\dot\omega_z+\omega_x\omega_y(J_y-J_x)
\end{aligned}
$$

Ordinarily, these equations would introduce many terms to account for the control. However, in the 2D approximation, many of the terms go to zero, and we are left with only one ordinary differential equation to govern our satellite:

$$
\omega_x=\omega_y=0\quad\Rightarrow\quad\dot\omega_x=\dot\omega_y=0
$$

$$
\begin{aligned}
T_x&=0\\
T_y&=0\\
T_z&=J_z\dot\omega_z
\end{aligned}
$$

As shown above, we are now left with the ODE of $$T_z=J_z\dot\omega_z$$, where $$J_z$$ is the moment of inertia matrix of the satellite about the z axis, and $$\dot\omega_z$$ is the angular acceleration of the satellite about the z axis.

In order to rotate the satellite to perform tracking operations on the Earth, we model a reaction wheel inside the satellite. The 3D equation for a reaction wheel is below:

$$
\dot{\boldsymbol\omega}_s=J_s^{-1}\left[\mathbf T_d-\mathbf T_w-\boldsymbol\omega_s\times(J_s\boldsymbol\omega_s+\mathbf h_w)\right]
$$

This again introduces many terms into our model, which we then simplify as follows:

$$
h_{wz}=J_w\omega_w,\qquad \boldsymbol\omega_s=\omega_{sz}\hat{\mathbf z}
$$

$$
\dot\omega_{sz}=J_{sz}^{-1}(T_{dz}-T_w)
$$

$$
T_w=\frac{dh_w}{dt}=\frac{d}{dt}(J_w\omega_w)=J_w\dot\omega_w
$$

$$
J_{sz}\dot\omega_{sz}=T_{dz}-J_w\dot\omega_w
$$

Where $$h$$ is the angular momentum, the subscripts s and w represent the satellite and reaction wheel respectively, $$T_d$$ the disturbance torque, and $$T_w$$ the reaction wheel torque. The $$J_w\dot\omega_w$$ term equals the $$T_c$$ term from the proportional control section of this paper. The final result combines the first ODE with the reaction wheel ODE, so we still only have one differential equation to model the satellite.

The next step is to determine what the disturbance torque $$T_{dz}$$ is. The true formulation for disturbance forces and torques in space are quite complex, so we make a few assumptions to simplify our model:

1. Light that is reflected off the solar panels does not diffuse (does not scatter randomly).
2. Satellite panels absorb 85% of light and reflect 15%.
3. Satellite distance from the sun is always 1 AU = 149,597,893 km.
4. Tangential (drag) force from solar radiation is negligible.
5. Planar 2D (XY plane).
6. Rigid body with constant inertia.
7. Solar radiation is the only disturbance; gravitational waves, magnetic torques, and all other forms of disturbance (including sensor noise) are negligible.
8. Constant solar flux.
9. No eclipses (never behind Earth's shadow).
10. Only the front face of the satellite is lit (so no forces on the backside of solar panels).
11. Force acts at a single center of pressure.
12. Incidence angle (rays hitting the solar panels) depends only on orbital position of the satellite.

We again start by acquiring the equations from a research paper, then simplifying the model using the above assumptions to make it match our model. We use "Mathematical Model of the Solar Radiation Force and Torques Acting on the Components of a Spacecraft" from NASA written by R. M. Georgevic to acquire our initial model of the disturbance torque due to solar radiation.

The first equations we use are the following:

$$
F_I=F_N\cos\theta,\qquad F_N=\frac{K_{\mathrm{SRP}}}{r_{SP}^2}S
$$

$$
K_{\mathrm{SRP}}=1.0227\times10^{17}\ \mathrm{kg\,m/s^2}
$$

These equations assume both a perpendicular and tangential direction of solar radiation on the satellite. However, as per our assumptions above, we ignore the tangential component and the equation simplifies to:

$$
\begin{aligned}
P_I&=F_I\cos\theta=F_N\cos^2\theta\\
P_R&=\beta\gamma F_N\cos^2\theta\\
F_D&=\frac{2\gamma}{3}(1-\beta)F_N\cos\theta
\end{aligned}
$$

The total perpendicular force is:

$$
P_N=P_I+P_R+F_D
$$

Substituting the proper variables into the above equation yields:

$$
P_N=F_N\left[(1+\beta\gamma)\cos^2\theta+\frac{2\gamma}{3}(1-\beta)\cos\theta\right]
$$

$$
T=rP_N
$$

T represents the torque from the perpendicular solar radiation force $$P_N$$, beta the portion specularly (non-diffusively) reflected photons, which as per our first assumption in the aforementioned list, is equal to 1. Gamma is the portion of photons reflected off the satellite, which, as per the second assumption in the aforementioned list, is equal to 0.15. Lastly, theta is the angle of the solar rays onto the satellite.

After substituting our assumed values into the equation, we approach a much simpler equation:

$$
P_N=1.15F_N\cos^2\psi
$$

$$
T=1.15rF_N\cos^2\psi
$$

We use psi here instead of theta as in the previous paragraph in order to prevent confusion with our previously defined theta in the equations of motion. $$F_N$$ from the above image is:

$$
F_N=\frac{K_{\mathrm{SRP}}}{r_{SP}^2}S
=\frac{1.0227\times10^{17}}{(1.496\times10^{11})^2}S
$$

Where $$S$$ is the surface area of the satellite affected by solar radiation. In the above equation, psi is not defined. Therefore, we employ the final assumption in our list to obtain an equation for psi:

$$
\psi=\omega_ot+\psi_0
$$

Where $$\omega_o$$ is the orbital angular velocity of the satellite (equal to approximately $$7.29\times10^{-5}$$ radians/second), and $$\psi_0$$ is the initial orbital angle of the satellite. After substituting this definition into the equation for the disturbance torque, we finally achieve the equation:

$$
T=T_d=1.15rF_N\cos^2(\omega_ot+\psi_0)
$$

Which we can then substitute into our ODE for the satellite:

$$
J_z\dot\omega_z=1.15rF_N\cos^2(\omega_ot+\psi_0)-J_w\dot\omega_w
$$

Where $$r$$ is the distance from the center of mass to the center of pressure. This value can actually be 0 if the center of pressure and mass are at the same location. However, this is one of the assumptions that we do not make.

## 5. Controller Design and Transfer Functions

The system is decoupled into two independent closed-control loops for speed and attitude control: a PID controller for attitude and a PI controller for speed. A PID controller is used for the attitude controller as this measurement needs to be more precise and stable as small errors in attitude result in large deviations in distance based on the height of the satellite.

- **Attitude (PID):** The integral acts on the error and the P and D terms act on the measured angle.
- **Velocity (PI):** Both terms act on the error.
- **Disturbances:** Disturbances are accounted for in the system ($$\tau_d$$ and $$F_d$$); these would be a result of effects of solar radiation.
- **Transfer Functions (G and H):** These map the input torques/forces into their respective accelerations.

Block diagrams can be seen below for each of these controllers.

<figure style="margin: 1.5rem auto; max-width: 520px; text-align: center;">
  <img src="{{ '/assets/images/satellite-control/attitude-controller.png' | relative_url }}" alt="Attitude PID control block diagram" style="display: block; width: 100%; height: auto; margin: 0 auto;" />
  <figcaption style="font-size: 0.85rem; margin-top: 0.5rem;"><em>Figure 4. Attitude control block diagram.</em></figcaption>
</figure>

<figure style="margin: 1.5rem auto; max-width: 520px; text-align: center;">
  <img src="{{ '/assets/images/satellite-control/velocity-controller.png' | relative_url }}" alt="Velocity PI control block diagram" style="display: block; width: 100%; height: auto; margin: 0 auto;" />
  <figcaption style="font-size: 0.85rem; margin-top: 0.5rem;"><em>Figure 5. Velocity control block diagram.</em></figcaption>
</figure>

$$
G(s)=\frac{\Theta(s)}{T(s)}=\frac{1}{Js^2}
$$

$$
H(s)=\frac{V(s)}{F(s)}=\frac{1}{ms}
$$

## 6. Gain Selection

Based on our closed-loop system, we can write the closed-loop transfer functions to determine the behavior of the system as shown below. Some noteworthy behaviors are listed below:

- Zero steady-state error
- The attitude controller is a third-order loop.

$$
\frac{\Theta}{\Theta_0}=\frac{K_I}{Js^3+K_ds^2+K_ps+K_I}
$$

$$
\frac{\Theta}{\tau_d}=\frac{s}{Js^3+K_ds^2+K_ps+K_I}
$$

$$
\frac{V}{V_0}=\frac{K_{pv}s+K_{Iv}}{ms^2+K_{pv}s+K_{Iv}}
$$

$$
\frac{V}{F_d}=\frac{s}{ms^2+K_{pv}s+K_{Iv}}
$$

Using these Laplace equations we can determine the poles for this given system given the mass and polar moment of inertia of some given satellite with constraints on the system. The velocity control is not too important with the requirements being low settling time just to get to the target geosynchronous velocity quickly so we'll focus more on tuning the attitude control.

For tracking a small target, we need a very small overshoot ~3%, 0.7–0.95 damping ratio to lock on Jensen Huang quickly, and a small settling time ~5–15 s. We should prioritize a very small overshoot as a small overshoot in angle is a very large difference in distance over the Earth and would create messy data for the first few seconds. From these conditions, we can adjust the poles by tuning our controller constants to meet these constraints. Based on the conditions, we would just want to move the poles to the left and keep the imaginary component of the solution small.

Since the attitude controller has first-order and second-order metrics, we can approximate it as a second-order system by picking a small enough first-order settling time through picking a pole (real pole) and choosing omega and zeta to fulfill the following condition:

$$
\frac{5}{p}<\frac{1}{\zeta\omega_n}
$$

A solution to this system is outlined below to find estimates of the gains. (Note that for this example we are aiming for less than 3% overshoot and less than 10 s settling time.)

$$
\mathrm{MO}<3\%\quad\Rightarrow\quad\zeta>0.75
$$

$$
\zeta=0.9
$$

$$
t_s<10\ \mathrm{s}\quad\Rightarrow\quad\frac{4}{\zeta\omega_n}<10
$$

$$
\omega_n>\frac{4}{10\zeta}\quad\Rightarrow\quad\omega_n>0.44
$$

$$
\omega_n=0.5
$$

$$
\frac{5}{p}<2.222\quad\Rightarrow\quad p>2.25\quad\Rightarrow\quad p=3
$$

$$
\frac{\Theta}{\Theta_0}\approx\frac{J\omega_n^2p}{J(s^2+2\zeta\omega_ns+\omega_n^2)(s+p)}
$$

$$
=\frac{K_I}{Js^3+K_ds^2+K_ps+K_I}
$$

$$
\begin{aligned}
K_I&=J\omega_n^2p=0.75J\\
K_p&=J(2\zeta\omega_np+\omega_n^2)=2.95J\\
K_d&=J(p+2\zeta\omega_n)=3.9J
\end{aligned}
$$

Note that this does not take into account saturation torque of the satellite, usually quite small for most satellites, or the magnitude of the step. For a 10 kilometer sweep, this translates to a 0.016 degree step, and based on the Webapp from previous group works and the assumption that max torque scales linearly with step size, the max torque is below 1 N for a satellite assumed to have $$J=5000\ \mathrm{kg\,m^2}$$.

## References

1. V. Á. Pereira and F. de O. Fialho, "Attitude determination and control system simulation for low Earth orbit CubeSats: An implementation of reference generation, control strategies, and data management layers," engrXiv preprint 8500, n.d. [Available online](https://engrxiv.org/preprint/view/8500/13796). Accessed Dec. 7, 2026.
2. R. M. Georgevic, "Mathematical model of the solar radiation force and torques acting on the components of a spacecraft," Jet Propulsion Laboratory, California Institute of Technology, Pasadena, CA, USA, Tech. Memo. 33-494, Oct. 1971.
