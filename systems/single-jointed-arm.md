An arm is a quite versitile system, able to mount a variety of tools for performing different jobs: anything from picking up objects and placing them, to pressing buttons. 
It can be quite complex however, depending on the amount of joints, degrees of freedom, the mounted tool and so on. This complexity is both mechanical and in controlling the arm.

A single-jointed arm is a simplistic version, due to having only a single joint. It can still mount a variety of tools, but by virtue of having only one joint, can do less, reach less and such. 
It is still possible to have several degrees of freedom on that one joint, and even make it telescopic to open up more possibilities.

## Mechanics

Every arm is composed out of joints and ligaments. There are one of each on a single-jointed arm.
The ligament has a specific mass, shape and length, while the joint is typically a shaft unto which the ligament is mounted.
The motion of the shaft allows the rotation of the ligament around it as the axis of motion, thus its position is the position of the entire arm.

We would thus have the following quantities
- $m$ = mass of the ligament in _kg_.
- $l$ = length of the ligament in _meters_.
- $l_g$ = length from the start of the ligament until its center of gravity, in _meters_.
- $I$ = moment of inertia of the arm, describing it's tendency to rotate when a force is applied in _kg meters squared_ (_Newton's Second Law of Motion_ for rotation).
- $\alpha$ = angle between the ligament and the horizontal axis in _radians_. Also the position of the shaft.

There are 3 principal forces operating on the arm
- $T_g$ = the torque applied by gravity, trying to pull the arm down.
- $T_m$ = the torque applied by whatever moves the shaft. Typically a motor or some other actuator.
- $T_f$ = the torque applied from friction in the mechanical components, resisting the actuator motion. 

The gravitational force depends on the center of mass of the ligament. Because the arm is not parallel to the ground always, the amount of force pushing down
is dependent on the angle of the arm compared to the horizon. thus:

$$ T_g = mg * l_g * \cos{\alpha} $$

The force of the friction very much depends on the specific components that make up the rotating mechanism, making difficult to quantify without knowing more about the arm.
It can include things like bearing friction, gear friction and so on. Generally, when two moving mechanical components touch friction exists. We will leave it alone for now.

The force applied by the motor, assuming a typical DC brushless motor (which we typically use), is dependent on the specific motor, the current it is receiving and the gear ratio (if a gearbox is present). 
As a rule of thumb though, a motor will produce enough torque at a given moment to overcome opposing forces if it can, so instead we can look at its force in relation to the others:

$$ \sum \tau = I * \ddot{\alpha} $$ 

$$ T_m = I * \ddot{\alpha} + T_g + T_f $$

The moment of inertia is calculated based on the shape of the ligament, which is why we can't give a general value or formula, though it does depend on the length and mass. 
A uniform slender rod, for example, would have the following MOI::

$$ I = \frac{m * l^2}{3} $$

Let's put all this into some practice. Let us say that we want to
know how much force is needed to start raising the arm at _1 radians per second squared_ acceleration when it is parallel to the floor.
We can then see how much voltage the motor needs to provide us with such power. We will assume
no friction to simplify the problem.

We know that to resist gravity we must acheive the same force $T_g$. To acheive motion at an acceleation we would need to add force
on top of that, so:

$$ T_m = T_g + T_{move} $$

$$ T_m = m g l_g \cos{\alpha} + I * \ddot{\alpha} $$

If we want to know how much voltage is necessary to achieve such force, we must understand first
that a DC motor's torque is dependent on current

$$ T_m = G * K_t * i $$

Where $K_t$ is the motors torque constant, $i$ is the current in _amps_ and $G$ is the gear ratio. The relationship between the current 
and voltage of a motor is:

$$ V = i R + K_e \omega $$

$$ V = \frac{T_m}{K_t} * R + K_e \omega $$

Where 
- $V$ is the voltage in _volts_.
- $R$ is the interbal motor aramture resistence in _ohms_.
- $K_e$ is the Back EMF constant.
- $\omega$ is the angular velocity of the motor in _rads per sec_.

Let's try and plug everything in to calculate an exact value.
We'll be using a _NEO v1.1_ motor running an arm made up of a uniform slender rod with properties:
- $l$ = _1 meter_.
- $l_g$ = _0.5 meters_.
- $m$ = _0.2 kg_.

We would need to calculate several constants first:

$$ K_t = \frac{\tau_{stall}}{I_{stall}} = \frac{2.6}{105} = 0.0247 $$

$$ K_e = \frac{60}{2 \pi K_v} = \frac{60}{2 \pi 473} = 0.0202 $$

$$ R_{estimated} = \frac{V_{nominal}}{I_{stall}} = \frac{12}{105} = 0.114 $$

> [!NOTE]
> The above armature resistence is an estimation. Because
> the motor is 3-phased its resistence model is not simple to calculate,
> and very much dependent on the motor controller. 
> REV has not published this information.

$$ I = \frac{m * l^2}{3} = \frac{0.2 * 1^2}{3} = 0.066667 $$

Now we can plug into the equations:

$$ T_m = m g l_g \cos{\alpha} + I * \ddot{\alpha} = 0.2 * 9.8 * 0.5 * \cos{0} + 0.066667 * 1 = 1.0466 $$

$$ V = \frac{T_m}{K_t} * R + K_e \omega = \frac{1.0466}{0.0247} * 0.114 + 0.0202 * 0 = 4.83 $$

So we need to provide about 4.82 _volts_ to get the needed force to start lifting the arm.

> [!NOTE]
> This is, of course, an idealized voltage
> And would not produce the exact results as we have calculated.