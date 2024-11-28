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
## PID (Proportional-Integral-Derivative) controllers
## Feedforward controllers
While PID is a feedback controller, feedforward controllers take known kinematic properties of a system and assist the system's output to rely less on pure feedback. This can reduce oscillation as an error can be corrected before the error is created. In BunyipsLib, there are three feedforward controllers ported from WPILib that can be used. Each of these controllers have sets of new coefficients that can be tuned to model your system kinematically.

Feedforward is added to the end of your feedback output controller, such that `output = pid + ff`. A `CompositeController` will assist in the merging process of feedback and feedforward.
### SimpleMotorFeedforward
###### Simple permanent-magnet DC motor feedforward.
The SimpleMotorFeedforward is used for any simple motor with static friction, velocity, and acceleration gains.
The equation used for SimpleMotorFeedforward is:
$$K_s \cdot \text{sgn}(v(t)) + K_v \cdot v(t) + K_a \cdot a(t)$$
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

### ElevatorFeedforward
### ArmFeedforward