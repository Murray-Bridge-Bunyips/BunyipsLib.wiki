BunyipsLib has various built-in subsystems to assist in robot code creation. Some of these subsystems are required to use features such as RoadRunner, while other subsystems model common subsystems. Subsystems can also be internally composed (childed) through the `delegate()` method. This page will go over the general plug-n-play `BunyipsSubsystem` instances available as part of BunyipsLib.

The accompanying method documentation is available on every subsystem, which includes all the relevant methods for the `with`/`set` calls used to configure a subsystem. Be sure to read over them if you are planning on using this subsystem, as these methods may be the main ways to configure behaviours.

>[!IMPORTANT]
>Where required (such as when a plug-n-play subsystem is unsuitable), you are encouraged to make your own subsystem by extending `BunyipsSubsystem`! It is highly recommended to review the plug-n-play subsystems to copy semantics and conventions (as mentioned above).

# Task interaction with subsystems
Tasks often have to access subsystems to carry out the actions they are defined to do.

A problem quickly arises if tasks are to be set in a scheduled manner, where two different tasks try to access a single subsystem. This causes erratic hardware access as the actuators attempt to accept commands from two sources.

The dependency system is integrated into every task and paired with execution of a task via the `execute()` method.

Each `BunyipsSubsystem` is given one task which it may "own" at any time, as well as a default task to run continuously when it is not given a task to "own". As the subsystem updates through `update()`, the task attached to it will also be updated with one cycle of `run()`.

>[!IMPORTANT]
>The `execute()` method is actually a proxy for `run()`, which will attempt to schedule the task onto the subsystem for the subsystem to call `run()` when possible!

To assign a "dependency" to a task, simply call `task.on(BunyipsSubsystem, boolean)`, where the first argument is the subsystem and the second argument is conflict behaviour. If the boolean is set to true, any existing task currently running on the subsystem will be cancelled with `finishNow()`, and the new task will take the spot. If false, which is the default, the new task will not be scheduled and the currently scheduled task will continue execution.

Default tasks do not count as conflicts and will always be overridden.

>[!TIP]
>As many tasks are common to use on a single subsystem, many built-in tasks exist by accessing the `tasks` field on most subsystems! The most popular example is the `HoldableActuator` and the `holdableActuator.tasks.home()` task. Note that RoadRunner trajectories are also tasks!

When a subsystem is not running a scheduled task, the default task will be running. A default task is like any other task but is performing some continuous action such as holding a position.

>[!WARNING]
>Default tasks, when assigned, should never finish! This means if `poll()` is called on the task, it should never return true.

To assign a default task to a subsystem, either call `subsystem.setDefaultTask(...)` or `task.setAsDefaultTask()`.

>[!CAUTION]
>`task.setAsDefaultTask()` cannot be called if there is no set dependency on the task as set by `on`! However, this utility method is handy when assigning scheduler binds, as often using the integrated tasks means `on` has been automatically called for you.
>```java
>robot.subsystem.setDefaultTask(robot.subsystem.tasks.someTask()); // This works but repeats robot.subsystem which can get mixed up
>robot.subsystems.tasks.someTask().setAsDefaultTask(); // This is recommended, as this task is an internal task that calls `on(this, true)` 
>```

# Drive subsystems
Drive subsystems are special subsystems that implement the `Moveable` interface. A flowchart is provided below to indicate the relationship the drive subsystems have with the other forms of drivebase interaction, such as localization and accumulation. Further details of the specific implementations are covered in the [RoadRunner](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/RoadRunner) section.
<div align="center">
    <img src="https://github.com/user-attachments/assets/b3a7ff44-1ec8-4b36-8cc3-80a2e8107c65" width="75%" />
</div>
<br>

[Localizer](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.localization/-localizer/index.html) instances record pose deltas, passing them into an [Accumulator](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.localization.accumulators/-accumulator/index.html) which tallies up all pose deltas, exposed as part of the [Localizable](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.localization/-localizable/index.html) interface which is a subset of the [Moveable](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.drive/-moveable/index.html) interface. The Moveable interface exposes an additional method, `setPower()`, to set a target velocity vector.
```java
drive.setPower(Geometry.vel(1, 1, 0)); // Sets power to move the drive left-forward
drive.setPower(Geometry.zeroVel()); // Stops the drive
```

## [SimpleMecanumDrive](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.drive/-simple-mecanum-drive/index.html) and [SimpleTankDrive](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.drive/-simple-tank-drive/index.html)
The SimpleDrive variants exposes nullable Localizer instances, as Localizers are not expected to be used with a simple drive. This is most useful in TeleOp where you don't need to use any features from RoadRunner including localization - which may optimise your loop times if not reading from encoders.
```java
SimpleTankDrive simpleTankDrive = new SimpleTankDrive(Arrays.asList(hw.fl, hw.bl), Arrays.asList(hw.fr, hw.br));
SimpleMecanumDrive simpleMecanumDrive = new SimpleMecanumDrive(hw.fl, hw.bl, hw.fr, hw.br);
```

## [MecanumDrive](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.drive/-mecanum-drive/index.html) and [TankDrive](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.drive/-tank-drive/index.html)
The standard MecanumDrive and TankDrive classes are used in conjunction with RoadRunner v1.0 to provide localization and tasks to run RoadRunner trajectories. These instances will always be running localization and accumulation in the background, and are moreso the standard drive instances to use in BunyipsLib. More information regarding trajectories is covered in the [RoadRunner](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/RoadRunner) section.
```java
// See RoadRunner section for more information on driveModel, motionProfile, IMU, and mecanumGains parameters,
// as well as configuring the localizer and accumulator using withLocalizer and withAccumulator.
MecanumDrive mecanumDrive = new MecanumDrive(driveModel, motionProfile, mecanumGains, hw.fl, hw.bl, hw.br, hw.fr, hw.imu, hardwareMap.voltageSensor);
TankDrive tankDrive = new TankDrive(driveModel, motionProfile, tankGains, Arrays.asList(hw.fl, hw.bl), Arrays.asList(hw.fr, hw.br), hw.imu, hardwareMap.voltageSensor);
```

# [HoldableActuator](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems/-holdable-actuator/index.html)
The HoldableActuator is one of the most important built-in subsystems, modelling a generic arm that is able to hold a position and move to any desired position. It is doubly-compatible with the `Motor` class and normal `DcMotor` instances, allowing custom PIDs to be used.

A HoldableActuator takes in an instance of a `DcMotor` and by default, setting the power to 0 through `setPower()` will switch the arm to run to position to the current position of the arm. Setting powers manually will move the arm at raw speeds. This behaviour can be switched to pure setpoint control through the [withUserSetpointControl](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems/-holdable-actuator/with-user-setpoint-control.html) method.

HoldableActuators can have limit switches mapped to the top or bottom of their travel distance to home encoders, and can also be used to make tasks to run the arm to specific spots.

[Review the full API documentation](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems/-holdable-actuator/index.html) for more features the HoldableActuator is able to do, including homing, integrating several safety features such as steady-state detection and stall detection.

>[!CAUTION]
>It is highly recommended to review and use the safety features of `HoldableActuator`. Many features, namely stall detection, can help you avoid dangerous conditions where the motor is forcing against a hard stop, drawing several amps and heating up rapidly. Always, when configuring a new actuator, ensure it does not stall against an endpoint and the proper safety bounds have been set to allow BunyipsLib to try to recover from stall conditions.
>
>It is possible to find your motor's "stall current" via Hardware Tester, observing the amperage as the motor stalls against a hard stop.

# [Switch](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems/-switch/index.html)
The Switch subsystem is used for controlling a single servo as part of a subsystem. It offers bounds, toggling capabilities, and exposes several tasks for delta or positional control.

# [DualServos](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems/-dual-servos/index.html)
DualServos is a simplified version of Switch which only supports two fixed, known positions. It is useful for applications such as claws that use two servos and should only reflect two known positions.

# [BlinkinLights](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems/-blinkin-lights/index.html)
BlinkinLights manages a REV Blinkin LED Driver and provides a task interface to scheduling lighting patterns. It also comes with utility methods to send raw PWM pulses for debugging factory code issues.

# [Vision](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-vision/index.html)
The Vision subsystem handles Camera operations, and is explained in further detail in the [Vision](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Vision) section. Vision is not a traditional subsystem in the sense calculations will perform in the `periodic()` method, but instead offloads this to the internal [VisionPortal](https://ftc-docs.firstinspires.org/en/latest/apriltag/vision_portal/visionportal_overview/visionportal-overview.html) for data to be accessed via the BunyipsLib `Processor`. As such, there are no viable tasks that can be affixed to Vision.