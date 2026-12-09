---
layout: project
title: Geosynchronous Satellite Dynamics and Attitude Control
description: Planar satellite dynamics, Earth-surface pointing guidance, PI/PID control, disturbance modeling, and dominant-pole placement.
technologies: [System Dynamics, Feedback Control, State-Space Modeling, Pole Placement]
image: /assets/images/satellite-control/planar-tracking.png
---

This MAE 3260 System Dynamics group project investigates the control of a satellite in a circular, equatorial geosynchronous orbit. The objective is to regulate the orbital velocity while directing the satellite toward a hypothetical moving observation target on Earth's surface. The project develops a planar dynamic model, derives the reference attitude from orbital geometry, models solar radiation disturbances, and designs independent PI and PID controllers using transfer functions and pole placement.

**Project team:** Rishabh Dholakia, Wasif Atcha, Ahmed Arif, and Harrison Cai.

## 1. System Overview and Mathematical Model

### 1.1. System geometry and assumptions

![Planar satellite tracking geometry]({{ '/assets/images/satellite-control/planar-tracking.png' | relative_url }})
*Figure 1. Two-dimensional satellite tracking model showing orbital velocity, actual pointing angle, desired pointing angle, and attitude error. Geometry is not to scale.*

The satellite is assumed to remain in a circular equatorial orbit at approximately 35,786 km above Earth's surface. Translational and rotational dynamics are decoupled, and attitude motion is restricted to a single axis normal to the orbital plane. Mass, moment of inertia, and orbital radius are assumed constant. The reference velocity is constant, while the reference attitude varies with the position of the observation target.

| Parameter | Description | Value |
|---|---|---:|
| $h$ | Orbital altitude | 35,786 km |
| $R_E$ | Earth radius (equatorial approximation) | 6,378 km |
| $r$ | Orbital radius, $R_E+h$ | 42,164 km |
| $v_{\mathrm{ref}}$ | Reference orbital velocity | 3.075 km/s |
| $\omega_o$ | Orbital angular velocity | $7.29\times10^{-5}$ rad/s |
| $m$ | Satellite mass | Not specified |
| $J$ | Satellite moment of inertia about the pointing axis | 5,000 kg·m² (gain-selection example) |
| $J_w$ | Reaction wheel moment of inertia | Not specified |

The attitude $\theta$ and reference attitude $\theta_{\mathrm{ref}}$ are measured relative to the nadir direction, and the tracking error is defined as

$$
e_\theta=\theta_{\mathrm{ref}}-\theta.
$$

*Geometry convention:* The original report lists 6,371 km in its overview and 6,378 km in its reference-attitude sketch. The equatorial radius of 6,378 km is used consistently here because it agrees with the stated altitude and orbital radius. This is a simplified fixed-radius model, not a complete orbit-propagation model.

### 1.2. Open-loop equations of motion

Applying Newton's second law in the tangential direction gives

$$
m\dot v=F_c+F_d,
$$

where $F_c$ is the commanded tangential force and $F_d$ is an external disturbance force.

The rotational equation follows from the moment balance about the pointing axis:

$$
J\ddot\theta=-J_w\dot\omega_w+\tau_d=\tau_c+\tau_d,
$$

where $\omega_w$ is reaction wheel angular velocity, $\tau_c=-J_w\dot\omega_w$ is the control torque applied to the satellite, and $\tau_d$ is the disturbance torque. Accelerating the reaction wheel generates an opposing torque on the spacecraft body.

For the planar reduction of the full rigid-body dynamics, see Section 5.1.

## 2. Determining Reference Values

### 2.1. Orbital velocity reference

For the assumed circular geosynchronous orbit, the velocity reference is approximately constant. The reference angular velocity and orbital radius give

$$
v_{\mathrm{ref}}=r\omega_o\approx 3.07\ \mathrm{km/s}.
$$

The control model treats changes in velocity as perturbations about the nominal orbit. It does not explicitly model radial dynamics or changes in orbital altitude.

### 2.2. Attitude reference

Unlike the orbital velocity reference, the reference attitude is time-dependent. Reference generation is a guidance problem distinct from the feedback-control problem: the guidance subsystem supplies the desired angle, while feedback uses measurements of attitude and angular velocity to regulate the spacecraft.

The satellite and observation target positions are assumed known. Following the Earth Surface Tracking reference mode described by Pereira and Fialho [1], the planar restriction allows the desired orientation to be determined using the relative longitude $\beta$.

![Reference attitude geometry]({{ '/assets/images/satellite-control/reference-attitude.png' | relative_url }})
*Figure 2. Reconstructed Earth-surface pointing geometry. The relative longitude and orbital radius determine the desired off-nadir attitude.*

Taking the center of Earth as the origin and placing the satellite on the positive horizontal axis, the components of the target position relative to the satellite are

$$
\begin{aligned}
x_{\mathrm{LOS}}&=R_E\cos\beta-r,\\
y_{\mathrm{LOS}}&=R_E\sin\beta.
\end{aligned}
$$

Measuring the reference angle from the direction toward Earth's center gives

$$
\tan\theta_{\mathrm{ref}}=\frac{R_E\sin\beta}{r-R_E\cos\beta}.
$$

The desired angle can therefore be expressed using the two-argument arctangent:

$$
\boxed{\theta_{\mathrm{ref}}=\operatorname{atan2}\left(R_E\sin\beta,\;r-R_E\cos\beta\right)}.
$$

This geometry applies to an unobstructed line of sight within the assumed equatorial plane. Target visibility and reference-rate limits are not implemented in the original model.

## 3. Controller Design and Transfer Functions

### 3.1. Orbital velocity control — PI

A conventional proportional-integral controller is used for velocity regulation. Both proportional and integral action operate on the velocity tracking error. Integral action is included to reject steady disturbance forces and eliminate steady-state error for a constant reference, provided the closed loop is stable.

$$
\begin{aligned}
e_v&=v_{\mathrm{ref}}-v,\\
z_v&=\int_0^t e_v(\lambda)\,d\lambda,\\
F_c&=K_{pv}e_v+K_{Iv}z_v.
\end{aligned}
$$

Substitution into the translational equation gives

$$
m\dot v=K_{pv}(v_{\mathrm{ref}}-v)+K_{Iv}z_v+F_d.
$$

![PI velocity feedback block diagram]({{ '/assets/images/satellite-control/velocity-controller.png' | relative_url }})
*Figure 3. Closed-loop velocity control with a PI controller, force disturbance input, and unity feedback.*

Under zero initial conditions, the open-loop plant and closed-loop velocity transfer functions are

$$
H(s)=\frac{V(s)}{F(s)}=\frac{1}{ms},
$$

$$
\frac{V(s)}{V_{\mathrm{ref}}(s)}=\frac{K_{pv}s+K_{Iv}}{ms^2+K_{pv}s+K_{Iv}},
$$

$$
\frac{V(s)}{F_d(s)}=\frac{s}{ms^2+K_{pv}s+K_{Iv}}.
$$

The uncontrolled velocity plant is first order, but the PI-controlled system is second order. The reference transfer function retains a finite zero; its transient response must therefore account for both poles and the zero.

### 3.2. Attitude control — PID with internal feedback

A PID controller is used to regulate attitude, since small pointing deviations can correspond to large surface-position errors. In the internal-feedback formulation, the proportional and derivative terms act on the measured attitude and angular velocity, while integral action operates on the tracking error.

$$
\begin{aligned}
z_\theta&=\int_0^t(\theta_{\mathrm{ref}}-\theta)\,d\lambda,\\
\tau_c&=-K_{p\theta}\theta-K_{d\theta}\dot\theta+K_{I\theta}z_\theta.
\end{aligned}
$$

Here the integrand is evaluated at the integration variable $\lambda$. The closed-loop rotational equation is

$$
J\ddot\theta=-K_{p\theta}\theta-K_{d\theta}\dot\theta+K_{I\theta}z_\theta+\tau_d.
$$

![PID attitude feedback block diagram]({{ '/assets/images/satellite-control/attitude-controller.png' | relative_url }})
*Figure 4. Attitude controller with integral action on tracking error and proportional/derivative feedback on measured output. The two internal feedback paths in the original sketch are combined into one equivalent block.*

The rotational plant is

$$
G(s)=\frac{\Theta(s)}{T(s)}=\frac{1}{Js^2}.
$$

The resulting closed-loop transfer functions are

$$
\boxed{\frac{\Theta(s)}{\Theta_{\mathrm{ref}}(s)}=\frac{K_{I\theta}}{Js^3+K_{d\theta}s^2+K_{p\theta}s+K_{I\theta}}},
$$

$$
\frac{\Theta(s)}{T_d(s)}=\frac{s}{Js^3+K_{d\theta}s^2+K_{p\theta}s+K_{I\theta}}.
$$

### 3.3. Justification of internal feedback

Compared with a conventional error-based PID controller, the internal-feedback formulation removes the finite zeros from the attitude reference-to-output transfer function without changing its characteristic polynomial. It also avoids direct proportional and derivative responses to sudden changes in the reference angle. The conventional PI velocity controller does not share this zero-free property.

The zero-free attitude transfer function simplifies dominant-pole design because its transient response is governed primarily by the selected poles. Nevertheless, eliminating zeros does not inherently improve tracking of arbitrary time-varying references. Fixed-gain control is proposed under the assumption that the desired attitude changes slowly compared with the closed-loop dynamics. Numerical simulation is required to validate that assumption.

## 4. State-Space Representation

The physical system has three states: angular position, angular velocity, and orbital velocity. The integral actions introduce two additional states, producing a fifth-order closed-loop system.

Define the state, input, and output vectors as

$$
\mathbf{x}=\begin{bmatrix}\theta&\dot\theta&z_\theta&v&z_v\end{bmatrix}^{\mathsf T},
$$

$$
\mathbf{u}=\begin{bmatrix}\theta_{\mathrm{ref}}&\dot\theta_{\mathrm{ref}}&\tau_d&v_{\mathrm{ref}}&F_d\end{bmatrix}^{\mathsf T},\qquad
\mathbf{y}=\begin{bmatrix}\theta&v\end{bmatrix}^{\mathsf T}.
$$

The reference angular-velocity input is retained from the original report, even though it is unused in the selected control law. The governing equations can be expressed in standard form:

$$
\dot{\mathbf{x}}=A\mathbf{x}+B\mathbf{u},\qquad
\mathbf{y}=C\mathbf{x}+D\mathbf{u}.
$$

### 4.1. State matrix

$$
A=\begin{bmatrix}
0&1&0&0&0\\
-\frac{K_{p\theta}}{J}&-\frac{K_{d\theta}}{J}&\frac{K_{I\theta}}{J}&0&0\\
-1&0&0&0&0\\
0&0&0&-\frac{K_{pv}}{m}&\frac{K_{Iv}}{m}\\
0&0&0&-1&0
\end{bmatrix}.
$$

### 4.2. Input, output, and feedthrough matrices

$$
B=\begin{bmatrix}
0&0&0&0&0\\
0&0&\frac{1}{J}&0&0\\
1&0&0&0&0\\
0&0&0&\frac{K_{pv}}{m}&\frac{1}{m}\\
0&0&0&1&0
\end{bmatrix},
$$

$$
C=\begin{bmatrix}1&0&0&0&0\\0&0&0&1&0\end{bmatrix},\qquad
D=\begin{bmatrix}0&0&0&0&0\\0&0&0&0&0\end{bmatrix}.
$$

The attitude reference enters exclusively through its integral state, while the velocity reference enters through both proportional and integral action. The second column of $B$ is zero because the attitude controller does not apply derivative action to the reference.

The matrices are constant under the assumed fixed mass, inertia, and orbital radius, so the controlled model is linear time-invariant (LTI) with exogenous reference and disturbance inputs. The block-decoupled structure permits the two controllers to be tuned independently.

## 5. Vehicle Dynamics and Solar Radiation Disturbances

### 5.1. Planar rigid-body and reaction wheel dynamics

The Earth Surface Tracking reference frame described in [1] provides the basis for the planar simplification. For a rigid body with principal moments of inertia $J_x$, $J_y$, and $J_z$, Euler's rotational equations are

$$
\begin{aligned}
T_x&=J_x\dot\omega_x+(J_z-J_y)\omega_y\omega_z,\\
T_y&=J_y\dot\omega_y+(J_x-J_z)\omega_z\omega_x,\\
T_z&=J_z\dot\omega_z+(J_y-J_x)\omega_x\omega_y.
\end{aligned}
$$

For planar rotation, $\omega_x=\omega_y=0$, leaving $T_z=J_z\dot\omega_z$. The reaction wheel model in vector form is

$$
\dot{\boldsymbol\omega}_s=\mathbf{J}_s^{-1}\left[\boldsymbol\tau_d-\boldsymbol\tau_w-\boldsymbol\omega_s\times(\mathbf{J}_s\boldsymbol\omega_s+\mathbf{h}_w)\right],
$$

where $\mathbf{h}_w$ is the wheel angular momentum. Restricting the satellite and wheel angular velocities to the same axis eliminates the cross-product term. With $\omega_z=\dot\theta$, the governing equation reduces to

$$
J\ddot\theta=\tau_d-J_w\dot\omega_w.
$$

### 5.2. Solar radiation pressure model

Solar radiation pressure is the only explicitly modeled environmental disturbance. The disturbance formulation is adapted from Georgevic [2]. The assumptions include planar motion, rigid geometry, constant solar flux and Sun-spacecraft distance of approximately 1 AU, negligible tangential radiation force, no diffuse reflection, no eclipses, illumination of the front face only, and a single center of pressure. The panels absorb 85% and specularly reflect 15% of incident radiation. Other disturbances and sensor noise are neglected.

Define the normal-incidence radiation force as

$$
F_N=\frac{K_{\mathrm{SRP}}}{r_{SP}^{2}}S,
$$

where $S$ is the exposed area, $r_{SP}$ is the Sun-spacecraft distance, and the report uses $K_{\mathrm{SRP}}=1.0227\times10^{17}\ \mathrm{kg\,m/s^2}$ with distance in meters and area in square meters.

Let $\gamma$ be the fraction of radiation reflected and $b_s$ be the specular fraction of the reflected radiation (denoted $\beta$ in the original solar model; renamed here to distinguish it from relative longitude). For incidence angle $\psi$, the perpendicular force components are

$$
\begin{aligned}
P_I&=F_N\cos^2\psi,\\
P_R&=b_s\gamma F_N\cos^2\psi,\\
F_D&=\frac{2\gamma}{3}(1-b_s)F_N\cos\psi.
\end{aligned}
$$

Summing the components,

$$
P_N=F_N\left[(1+b_s\gamma)\cos^2\psi+\frac{2\gamma}{3}(1-b_s)\cos\psi\right].
$$

With $b_s=1$ and $\gamma=0.15$, the illuminated-face expression simplifies to

$$
P_N=1.15F_N\cos^2\psi.
$$

Using an effective moment arm $\ell_{cp}$ from the center of mass to the center of pressure, the report approximates the disturbance torque as $\tau_d=\ell_{cp}P_N$. The incidence angle is assumed to depend only on the orbital phase:

$$
\psi(t)=\omega_ot+\psi_0.
$$

Thus the report's simplified disturbance equation is

$$
\boxed{\tau_d(t)=1.15\ell_{cp}F_N\cos^2(\omega_ot+\psi_0)}.
$$

Substituting into the reaction wheel equation gives

$$
J\ddot\theta=1.15\ell_{cp}F_N\cos^2(\omega_ot+\psi_0)-J_w\dot\omega_w.
$$

The original expression is an approximation for the illuminated face. Extending it over a full orbit would incorrectly produce radiation force on the unilluminated side; a front-face-only implementation would set that force to zero when $\cos\psi\leq0$. The report also does not specify the exposed area, effective moment arm, or a quantitative tangential disturbance model. These limitations prevent numerical validation of the disturbance magnitude.

## 6. Gain Selection and Transient Response

### 6.1. Attitude performance requirements

The primary design objective is accurate pointing with low overshoot and a short settling time. Attitude control is prioritized because angular deviations can produce significant surface-position errors at geosynchronous altitude.

| Performance metric | Design target |
|---|---:|
| Maximum overshoot | Less than 3% |
| Damping ratio | Approximately 0.7–0.95 |
| Settling time | Approximately 5–15 s; less than 10 s in the example |

The attitude subsystem is third order. By placing its third pole sufficiently far to the left of the dominant complex pole pair, the system can be approximated by a second-order response.

### 6.2. Dominant-pole placement

For damping ratio $\zeta$, natural frequency $\omega_n$, and a non-dominant real pole at $s=-p$, the desired characteristic polynomial is

$$
J(s+p)(s^2+2\zeta\omega_ns+\omega_n^2).
$$

The report uses the pole-separation condition

$$
\frac{5}{p}<\frac{1}{\zeta\omega_n},
$$

so the non-dominant pole decays much faster than the dominant pair. For the second-order approximation, the percent overshoot and 2% settling time are

$$
\mathrm{PO}=100e^{-\pi\zeta/\sqrt{1-\zeta^2}},\qquad t_s\approx\frac{4}{\zeta\omega_n}.
$$

The selected parameters are $\zeta=0.9$, $\omega_n=0.5\ \mathrm{rad/s}$, and $p=3\ \mathrm{s^{-1}}$. The pole-separation criterion is satisfied because $p>5\zeta\omega_n=2.25\ \mathrm{s^{-1}}$.

Matching the coefficients of the desired characteristic polynomial to the attitude transfer-function denominator gives

$$
\begin{aligned}
K_{d\theta}&=J(p+2\zeta\omega_n)=3.9J,\\
K_{p\theta}&=J(2p\zeta\omega_n+\omega_n^2)=2.95J,\\
K_{I\theta}&=Jp\omega_n^2=0.75J.
\end{aligned}
$$

For the example satellite inertia of $J=5{,}000\ \mathrm{kg\,m^2}$, the candidate gains and poles are

| Parameter | Calculated value |
|---|---:|
| $K_{p\theta}$ | 14,750 N·m/rad |
| $K_{I\theta}$ | 3,750 N·m/(rad·s) |
| $K_{d\theta}$ | 19,500 N·m·s/rad |
| Dominant poles | $-0.45\pm0.218j$ s⁻¹ |
| Non-dominant pole | $-3$ s⁻¹ |
| Approximate percent overshoot | 0.152% |
| Approximate 2% settling time | 8.89 s |

The numerical poles and second-order response estimates above are calculated from the gains and design parameters in the original report; they are not simulation results. All poles lie in the open left half-plane, so the ideal linear attitude loop is asymptotically stable. The estimated response satisfies the example design targets, but the exact third-order transient response and time-varying reference tracking remain to be verified.

### 6.3. Velocity gains and disturbance rejection

The velocity controller was not assigned numerical gains in the report. Its characteristic equation is

$$
ms^2+K_{pv}s+K_{Iv}=0.
$$

For positive mass, positive proportional and integral gains make the ideal velocity loop asymptotically stable. The two reference transfer functions have unity DC gain, while the disturbance transfer functions have zero DC gain. Accordingly, stable unsaturated loops reject constant additive disturbances and achieve zero steady-state error for constant references. This does not imply perfect tracking of a moving reference or complete rejection of periodic solar radiation disturbances.

## 7. Design Assessment and Limitations

The project establishes a fifth-order, decoupled closed-loop model and analytical candidate gains for attitude regulation. The original group report provides a preliminary estimate of the torque required for a small pointing step using a web application from previous coursework. The application output and its assumptions are not included, and the report gives torque in units of force. The estimate is therefore not treated as a verified actuator-sizing result.

The ideal model assumes constant inertia, a fixed circular orbit, known reference positions, and independent velocity and attitude dynamics. Reaction wheel torque saturation, momentum accumulation, sensor noise, full three-dimensional motion, orbital perturbations, and target visibility are not explicitly modeled. Further work would include numerical simulation of the full third-order attitude response, time-varying reference tracking and solar radiation disturbances, followed by assessment of reaction wheel torque and momentum limits and validation of the orbital dynamics model.

The project demonstrates force and moment balances, Laplace-domain modeling, feedback block diagrams, PI/PID control, steady-state error analysis, disturbance rejection, state-space modeling, and dominant-pole placement. It is a preliminary analytical control-system design rather than a demonstrated satellite tracking implementation.

## References

1. V. Á. Pereira and F. de O. Fialho, "Attitude determination and control system simulation for low Earth orbit CubeSats: An implementation of reference generation, control strategies, and data management layers," engrXiv preprint 8500, [available online](https://engrxiv.org/preprint/view/8500/13796). Accessed December 7, 2026.
2. R. M. Georgevic, "Mathematical model of the solar radiation force and torques acting on the components of a spacecraft," Jet Propulsion Laboratory, California Institute of Technology, Pasadena, CA, USA, Technical Memorandum 33-494, October 1971.
