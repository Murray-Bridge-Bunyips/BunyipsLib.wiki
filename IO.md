In BunyipsLib, there are various utility classes that handle inputs and outputs. Thes features span from external features such as FtcDashboard, to items such as encoders and reading from input devices. This article generalises some of the most important operations related to I/O.

# Input
## Gamepad
## Encoders
## IMU
## Limit Switches
## Servos
## Optimising

# Output
## Telemetry
## FtcDashboard
## The Motor class
## The System Controller
### PID (Proportional-Integral-Derivative) controllers
>[!CAUTION]
>`PIDController` (and variants `PDController` and `PController`) are actually just instances of `PIDFController`, so the `setCoefficients` call will expect **four parameters (for P, I, D, F).**

### Feedforward controllers
While PID is a feedback controller, feedforward controllers take known kinematic properties of a system and assist the system's output to rely less on pure feedback. This can reduce oscillation as an error can be corrected before the error is created. In BunyipsLib, there are three feedforward controllers ported from WPILib that can be used. Each of these controllers have sets of new coefficients that can be tuned to model your system kinematically.

Feedforward is added to the end of your feedback output controller, such that `output = pid + ff`. A `CompositeController` will assist in the merging process of feedback and feedforward.
>[!TIP]
>Be sure to use the same process as your feedback controllers using FtcDashboard to tune quickly! The composing controllers section below will elaborate on how `setCoefficients` calls work with multiple controllers.

#### SimpleMotorFeedforward
###### Simple permanent-magnet DC motor feedforward.
The SimpleMotorFeedforward is used for any simple motor with static friction, velocity, and acceleration gains.
The equation used for SimpleMotorFeedforward is:
$$f(t)=K_s \cdot \text{sgn}(v(t)) + K_v \cdot v(t) + K_a \cdot a(t)$$
```java
SimpleMotorFeedforward smf = new SimpleMotorFeedforward(
        0.0, // kS
        0.0, // kV
        0.0, // kA
        () -> motorClassMotor.getVelocity(), // v(t) velocity supplier
        () -> motorClassMotor.getAcceleration() // a(t) acceleration supplier - assumes you're using a Motor instance
);
```
Note that if you're not using `kV` or `kA`, you don't need to supply velocity or acceleration information (returning `() -> 0` will work).

>[!TIP]
>If possible, use an ElevatorFeedforward or ArmFeedforward to model your system! This feedforward is a general feedforward used if there are no better kinematic models. The other two feedforward controllers also have SimpleMotorFeedforward components, so nothing is lost.

#### ElevatorFeedforward
###### Simple elevator feedforward modelled as a lift _constantly_ acting against the force of gravity.
The ElevatorFeedforward is the same as the SimpleMotorFeedforward but includes an extra gain for the constant force of gravity.
The equation used is:
$$f(t)=K_s \cdot \text{sgn}(v(t)) + K_v \cdot v(t) + K_a \cdot a(t) + K_g$$
>[!TIP]
>To tune `kG`, set all of your other coefficients to zero, then increase `kG` until the arm can hold itself relatively in place (to zero out against the force of gravity).
```java
ElevatorFeedforward ef = new ElevatorFeedforward(
        0.0, // kS
        0.0, // kG
        0.0, // kV
        0.0, // kA
        () -> motorClassMotor.getVelocity(), // v(t) velocity supplier
        () -> motorClassMotor.getAcceleration() // a(t) acceleration supplier
);
```
As with SimpleMotorFeedforward, the velocity and acceleration suppliers can be set to zero if you don't plan on using kV or kA.

#### ArmFeedforward

As with SimpleMotorFeedforward, the angular velocity and acceleration suppliers can be set to zero (returning `DegreesPerSecond.zero()` and `DegreesPerSecondPerSecond.zero()`) if you don't plan on using kV or kA.

#### Composing Feedforward with Feedback