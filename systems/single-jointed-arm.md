An arm is a quite versatile system, able to mount a variety of tools for performing different jobs: anything from picking up objects and placing them, to pressing buttons. 
It can be quite complex however, depending on the amount of joints, degrees of freedom, the mounted tool and so on. This complexity is both mechanical and in controlling the arm.

A single-jointed arm is a simplistic version, due to having only a single joint. It can still mount a variety of tools, but by virtue of having only one joint, can do less, reach less and such. 
It is still possible to have several degrees of freedom on that one joint, and even make it telescopic to open up more possibilities.

<img width="736" height="550" alt="image" src="https://github.com/user-attachments/assets/d9364145-4c2d-4413-9a2e-28a58e97408b" /><br/>
A single-jointed arm with the join through the middle of the ligament.

<img width="1727" height="1300" alt="image" src="https://github.com/user-attachments/assets/4b474779-94eb-4a87-b99b-17adc005ee2c" /><br/>
A single-jointed telescopic arm.

## Mechanics

Every arm is composed out of joints and ligaments. There are one of each on a single-jointed arm.
The ligament has a specific mass, shape and length, while the joint is typically a shaft unto which the ligament is mounted.
The motion of the shaft allows the rotation of the ligament around it as the axis of motion, thus its position is the position of the entire arm.

<img width="357" height="266" alt="image" src="https://github.com/user-attachments/assets/b30e3109-c22a-480d-bf7b-8b8c112b1d23" />

We would thus have the following quantities
- $m$ = mass of the ligament in _kg_.
- $l$ = length of the ligament in _meters_.
- $l_g$ = length from the start of the ligament until its center of gravity, in _meters_.
- $J_{arm}$ = moment of inertia of the arm, describing it's tendency to rotate when a force is applied in _kg meters squared_ (_Newton's Second Law of Motion_ for rotation).
- $\alpha$ = angle between the ligament and the horizontal axis in _radians_. Also the position of the shaft.

There are three principal forces operating on the arm
- $\tau_g$ = the torque applied by gravity, trying to pull the arm down.
- $\tau_m$ = the torque applied by whatever moves the shaft. Typically a motor or some other actuator.
- $\tau_f$ = the torque applied from friction in the mechanical components, resisting the actuator motion. 

> [!NOTE]
> Torque is the force that causes an object to rotate around a fixed point. It is measured in _newton-meters_.
> Torque is composed of the linear force, and the distance from the axis of rotation at which it is applied.
> $\tau = F * r$

The gravitational force depends on the center of mass of the ligament. Because the arm is not parallel to the ground always, the amount of force pushing down is dependent on the angle of the arm compared to the horizon. thus:

$$ \tau_g = mg l_g \cos{\alpha} $$

<img width="271" height="224" alt="image" src="https://github.com/user-attachments/assets/11ec3cf3-f313-4f4e-b863-125e78097de3" /><br/>

The force of the friction very much depends on the specific components that make up the rotating mechanism, making difficult to quantify without knowing more about the arm.
It can include things like bearing friction, gear friction and so on. Generally, when two moving mechanical components touch friction exists. We will leave it alone for now.

The force applied by the motor, assuming a typical DC motor (which we typically use), is dependent on the specific motor, the current it is receiving and the gear ratio (if a gearbox is present). 
As a rule of thumb though, a motor will produce enough torque at a given moment to overcome opposing forces if it can, so instead we can look at its force in relation to the others:

$$ \sum \tau = J_{arm} \ddot{\alpha} $$ 

$$ \tau_m = J_{arm} \ddot{\alpha} + \tau_g + \tau_f $$

<img width="306" height="230" alt="image" src="https://github.com/user-attachments/assets/c0976b7e-985c-4987-b80a-adb7716608a2" /><br/>

The moment of inertia is calculated based on the shape of the ligament, which is why we can't give a general value or formula, though it does depend on the length and mass. 
A uniform slender rod, for example, would have the following MOI:

$$ J_{arm} = \frac{m l^2}{3} $$

Let's put all this into some practice. Let us say that we want to
know how much force is needed to start raising the arm at _1 radians per second squared_ acceleration when it is parallel to the floor.
We can then see how much voltage the motor needs to provide us with such power. We will assume
no friction to simplify the problem.

We know that to resist gravity we must achieve the same force $T_g$. To achieve motion at an acceleration we would need to add force
on top of that, so:

$$ \tau_m = \tau_g + \tau_{move} $$

$$ \tau_m = m g l_g \cos{\alpha} + J_{arm} \ddot{\alpha} $$

If we want to know how much voltage is necessary to achieve such force, we must understand first
that a DC motor's torque is dependent on current

$$ \tau_m = G K_t I_{motor} $$

Where $K_t$ is the motors torque constant, $I_{motor}$ is the current in _amps_ and $G$ is the gear ratio. The relationship between the current 
and voltage of a motor is:

$$ V = I_{motor} R + K_e \omega $$

$$ V = \frac{\tau_m}{K_t} R + K_e \omega $$

Where 
- $V$ is the voltage in _volts_.
- $R$ is the motor armature resistance in _ohms_. This is the electrical resistance in the motor coils.
- $K_e$ is the Back EMF constant.
- $\omega$ is the angular velocity of the motor in _rads per sec_.

> [!NOTE]
> The back Electromotive Force is caused by the relative motion of the motor armature and the magnetic field in it.
> The motor internals acts like a generator. Motion in it, produces voltage. This is not the same voltage as the one supplied by the motor controller / battery, but rather opposes it, reducing the total voltage and thus the current.

Let's try and plug everything in to calculate an exact value.
We'll be using a _NEO v1.1_ motor running an arm made up of a uniform slender rod with properties:
- $l$ = _1 meter_.
- $l_g$ = _0.5 meters_.
- $m$ = _0.2 kg_.

We would need to calculate several constants first:

$$ K_t = \frac{\tau_{stall}}{I_{stall}} = \frac{2.6}{105} = 0.0247 $$

> [!NOTE]
> A motor stall occurs when the motor is given maximum power but is unable to overcome the force opposing it, thus becoming stuck.
> In such a case, it will draw the maximum current (stall current) and produce the maximum torque (stall torque).
> Such information is typically provided in the motor specifications. We use these here since they provide a known pair
> of torque and current for the motor.

$$ K_e = \frac{60}{2 \pi K_v} = \frac{60}{2 \pi 473} = 0.0202 $$

> [!NOTE]
> A motor's _Kv_ constant describes the rotation speed per a _volt_ of voltage supplied when no load is applied, i.e. the free speed.
> Such information is typically provided in the motor specifications.

$$ R_{estimated} = \frac{V_{nominal}}{I_{stall}} = \frac{12}{105} = 0.114 $$

> [!NOTE]
> The above armature resistance is an estimation.
> Because the motor is 3-phased its resistance model is not simple to calculate, and very much dependent on the motor controller. 
> REV has not published this information.

$$ J_{arm} = \frac{m l^2}{3} = \frac{0.2 * 1^2}{3} = 0.066667 $$

Now we can plug into the equations:

$$ \tau_m = m g l_g \cos{\alpha} + J_{arm} \ddot{\alpha} = 0.2 * 9.8 * 0.5 * \cos{0} + 0.066667 * 1 = 1.0466 $$

Because the $\tau_{stall}$ of _NEO v1.1_ is 2.6 _newton-meter_, and the required torque is 1.0466, the motor has the capability to provide the required power.

$$ V = \frac{\tau_m}{K_t} R + K_e \omega = \frac{1.0466}{0.0247} * 0.114 + 0.0202 * 0 = 4.83 $$

So we need to provide about 4.82 _volts_ to get the needed force to start lifting the arm.

> [!NOTE]
> This is, of course, an idealized voltage and would not produce the exact results as we have calculated.
> We use it to try and demonstrate the relationship between the motor voltage and the arm motion.

These calculations help us in several respects:
- We can check if the motor can handle the arm, and if not, see what gear ratio would help.
- We can see how certain conditions affect the motor and what difficulties it may encounter, like how much work it takes to keep it in the air.
- We can formulate the control loop.

## Control

Controlling a single-jointed arm typically requires setting the arm to different positions (shaft angles), based on automation or driver input, and keeping it in place to perform that task. Operating a mounted tool, or telescopic extensions are outside the scope of this section.

Let us then define control function $V_{out}(\alpha_{target})$ which provides output voltage for the motor, given a target position. 

There are several options for out control function, using different types and combinations of open and closed control loops. For thr purpose of this article, we've
selected a specific combination which should fit our needs nicely. We are going to create three layers of control based around a feedback controller:
- A feedforward component will be used to counter gravitational forces.
- A feedback controller will provide the main driving force.
- A motion profile will create a smooth and measured motion for the arm.

A feedback controller as the core controller only makes sense, both eliminating the
need to come up with complex mathematical models, as well as handling unaccounted forces with no problem.

The existence of the gravitational forces acting on the arm would cause some difficulties for the feedback controller, given that they alter the amount of force
required to move the arm, and may compromise our gain tuning. A feedforward controller can be tuned to always counteract them, such
that from the perspective of the feedback controller, gravity does not affect the arm.

Lastly the motion profile can be used to smooth out the motion of the arm, given how delicate it may be to rough handling.

### Feed-Forward Controller

As specified, the point of this component is to counteract gravitational forces acting on the arm. For this to possible we must
first understand them a bit.

Recall that in the mechanics section we described this torque:

$$ \tau_g = mg l_g \cos{\alpha} $$

A keen observer will quickly notice that this is not a constant force, but rather changes
with changes to the position of the arm (specified by $\alpha$). So we've got a function here, 
and it is a cosine function even, with an amplitude of $mg l_g$ (describing the arm properties).

**SHOW COSINE FUNC**

Our feedforward controller can thus be defined as

$$ V_{ff} = K_g \cos{\alpha} $$

$K_g$ is the gain, both coverting to motor voltages and controlling the strength of
the response. We can either calculate it based on the arm properties, or tune it manually.
We will use the latter in reality, as to avoid problems with incorrect properties.

one important thing to remember is that this feedforward is not constant, and must be
re-calculated when the position changes, we will come back to this point when combining all the parts.

A properly tuned controller will be able to keep the arm in place on its own, and we will use it to hold it. 
A gain that is too will lead to gravity dropping the arm, while one that is too big will cause the arm to move. 

In manual tuning, the simplest approach is finding what motor output ($OutPercent$) is capable of holding the arm in place for a specific angle,
it can then be converted to the gain:

$$ K_g = \frac{OutPercent * V_{battery}}{\cos{\alpha_{measured}}} $$

> [!NOTE]
> We are working with voltages because PercentVBus is relative to the battery voltage
> which does change. We want to get the same output no matter the battery state.

### Feedback Controller

Here we would use a typical _PID_ controller which would rely on position measurements
to attempt to get the arm to a requested position. 

Given that gravity has been accounted for, this controller doesnt have to apply
much force to get the arm to move, fighting just friction. This should make both
tuning much easier and gains much smaller, avoiding classic overshooting or instability caused
by high gains.

It is likely that the _proportial_ component would be enough to get the job done, and in that case we could simplify it all down to

$$ V_{pid} = K_p (SP - PV) $$

Where:
- $K_p$ is the gain.
- $SP$ is the target position (set point).
- $PV$ is the current position (process variable).

For more on _PID_, read [here](../control-systems/PID.md).

### Motion Profile 

The motion profile is plugged upon both earlier controllers to smooth out the 
motion, and prevent overstressing the arm. 

We would seek either Trapezoid or Triangle profile, where the motion is divided into
- Acceleration to a desired speed.
- Cruise at desired speed. (only for trapezoid)
- Deceleration to stop.

**SHOW GRAPH OF THIS**

In either case, we would use linear mechanics to
calculate desired positions for the arm and plug them into our feedback controller.
This fragmentation allows us to force the arm to follow specific speeds and accelerations based
on the calculated mechanics.

Recall the behavior of a point object in constant acceleration:

$$ x = x_0 + v_0 t + \frac{1}{2} a t^2 $$

$$ v = v_0 + a t $$

Where
- $x$ is the resuling position.
- $v$ is the resuling velocity.
- $x_0$ is the initial position.
- $v_0$ is the initial velocity.
- $a$ is the acceleration.
- $t$ is the time passed.

Given this, a known acceleration, and a discrete-time control loop running
every $t$, we can calculate a desired _next position_.

$$ v_t = v_{t-1} + a t $$

$$ x_t = x_{t-1} + v_t t + \frac{1}{2} a t^2 $$

> [!NOTE]
> In the acceleration phase we would use $+a$. 
> In the deceleration phase we would use $-a$.

> [!NOTE]
> $t$ is the control loop cycle time, not the accumulated time.
> We should look one point forward in time, so as to specify where we should be in $t$ time, not where we were.

We can then feed this target position $x_t$ (and potentially $v_t$) into our feedback controller
to get it to move to that position. If the controller is well tuned, and the acceleration is sensible, 
it should be able to follow the position closely, thus staying close to the calculated velocity and acceleration.

For more on _motion profiling_, read [here](../control-systems/motion-profiling.md).

### Full Controller

With all out components ready, we can combine them and create the full controller. 
It would look something like this:

```
calculate(currentPosition, targetPosition):
    nextPosition = calculateMotionProfile(currentPosition, tartgetPosition)
    pidOut = kp * (nextPosition - currentPosition)
    ffOut = kg * cos(currentPosition)

    return pidOut + ffOut
```

This is a simplification, of course, but it shows how all the parts work together.

### Implementation

#### Sensors

#### On Robot Controller

#### On Motor Controller 