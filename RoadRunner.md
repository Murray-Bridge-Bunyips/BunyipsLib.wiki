RoadRunner (Road Runner) is a motion planning library, written for the FTC robotics competition. Designed primarily for autonomous robotic movement, it allows for complex path following and generation while maintaining control of velocity and acceleration. This enables bots to have more accurate and advanced path following capabilities.

> [!NOTE]
> RoadRunner is a significant portion of BunyipsLib, offering geometry utilities and forming the backbone for the trajectory builder.<br><br>Several modifications have been made to the library to provide modular configuration steps, a type-safe unit system, an all-in-one tuning OpMode, and complete integrations with the core BunyipsLib [Paradigms](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Paradigms). This article is the largest, as it is the most significant, so take some time to read up about the processes to familiarise yourself.<br><br>
> While similar, BunyipsLib RoadRunner is not upstream RoadRunner, and processes can vary significantly compared to the official methods.

# Terminology

Ensure to review the Geometry section of the [Paradigms](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Paradigms) page to learn about the Robot Coordinate System and units for poses, which are essential to learn.

You can also (optionally) find information about specific RoadRunner terminology used (localization, motion profile, dead wheel, open/closed loop) [here](https://learnroadrunner.com/before-you-start.html#terms-to-know) and [here](https://learnroadrunner.com/introduction.html#frequently-asked-questions).

# Hardware abstractions

> [!TIP]
> Review [this](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Subsystems#drive-subsystems) section from the Subsystems page for a quick overview of how RoadRunner drive and BunyipsLib components interact with each other.

The RoadRunner-compatible drive instances are the `MecanumDrive` and `TankDrive` instances.

These differ from the `SimpleMecanumDrive` and `SimpleTankDrive` instances and have more parameters in order to construct it. These parameters depend on what drive and localizer you choose to use.

Some additional hardware configuration from the Simple variants is required as shown in the below sections.

## Defining an IMU

To define an IMU (inertial measurement unit), initialise one as normal. For a `RobotConfig`, this implies using `getHardware()` on type `IMU`.
The robot should by default have an IMU exposed on the mapping `"imu"` on the Control Hub. Ensure to initialise the IMU with orientation. More details [here](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html).

This `IMU` instance will be used later when constructing your drive instance.

If using the Pinpoint, OTOS, 3-wheel, or tank drive for localization, you don't have to use the REV Hub IMU since they supply their own form of angle measurement, and you can use `IMUEx.none()` to pass in a "dummy" IMU when an `IMU` parameter appears on the drive constructor.

> [!TIP]
> In previous versions of BunyipsLib and RoadRunner, a `LazyImu` instance was mandated which lazily initialized the IMU in case it was not required. You can replicate that behaviour with the `IMUEx` and the `lazyInitialize` method. For more information, review the [IO](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/IO) section.

## Defining Dead Wheels

Odometry wheels are modelled from a limited `DcMotor` instance, where in RoadRunner, this is represented by the `RawEncoder`.

In `RobotConfig`, to define dead wheels, you can simply use the `getHardware()` method. Declare these as regular hardware if you're going to use them, and pass them into your localizer constructor for the `RawEncoder` parameters.

For example, for two-wheel odometry, with a parallel (`par`) and perpendicular (`perp`) wheel:

```java
// Deadwheels can be connected to ports with other motors on them! This is perfectly fine to do as directionality is unaffected on the actual motor.
hw.par = getHardware("br", RawEncoder.class, (d) -> d.setDirection(DcMotorSimple.Direction.FORWARD));
hw.perp = getHardware("bl", RawEncoder.class, (d) -> d.setDirection(DcMotorSimple.Direction.REVERSE)); // Directionality will be determined by tuning
```

> [!NOTE]
> Do **not** follow these steps if using a Pinpoint, as wheels are encapsulated by the `GoBildaPinpointDriver` hardware device instead. Do note that defining deadwheel directions to use with the Pinpoint **must** be done via the `PinpointLocalizer`, **NOT** through the `GoBildaPinpointDriver`. This is explained in the below Pinpoint section.

Other devices such as the Pinpoint and OTOS are constructed as normally through `getHardware()` in a `RobotConfig` (or by the conventional `hardwareMap`).

# Constructing

**Recall:** A _Localizer_ records small changes in position made by the robot within one hardware cycle. An _Accumulator_ tallies these small steps up to give the general pose of the robot.

To set a desired localizer and accumulator with your drive instance (`TankDrive` or `MecanumDrive`), pass them as arguments to the `withLocalizer()` and `withAccumulator()` methods on the constructor.

You do not have to call `withAccumulator` if you want to use a standard `Accumulator`, and you do not have to call `withLocalizer` if you want to use a standard `TankLocalizer` or `MecanumLocalizer` (depending on your drive instance)

An example for constructing a `MecanumDrive` (parameters not shown) looks like:

```java
drive = new MecanumDrive(...)
        .withLocalizer(...)
        .withAccumulator(...);
```

Specific instructions about localizer and accumulator selections are available in the next section.

To construct various parameters the main drive constructor will ask you for, builder classes are exposed. Instantiate these and call `.build()` at the end to construct your parameters. E.g.:

```java
DriveModel driveModel = new DriveModel.Builder()
        // Access various builder methods here as per Tuning...
        .build();
MotionProfile motionProfile = new MotionProfile.Builder()
        // Access various builder methods here as per Tuning...
        .build();
// For MecanumDrives
MecanumGains mecanumGains = new MecanumGains.Builder()
        // Access various builder methods here as per Tuning...
        .build();
// For TankDrives
TankGains tankGains = new TankGains.Builder()
        // Access various builder methods here as per Tuning...
        .build();
```

The tuning steps will guide you in finding these parameters and what to call on the builders.

## Localizers

The six main localizers used in RoadRunner are listed here. Picking a localizer depends on what hardware you have access to.

Additional Localizers exist with alternative/partial localization capabilities and can be read on the [official accompanying Javadoc](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.localization/index.html). Partial localizers cannot be tuned for as they do not function like these six standard localizers below.

<details>

<summary><h3>MecanumLocalizer (default for MecanumDrive)</h3></summary>

Uses the IMU and four Mecanum wheel encoders to localize the robot. Does not require localizer-specific parameters.

#### Using a MecanumLocalizer

Simply construct a `MecanumDrive` and ensure the four encoders are plugged into the wheels. This is the default localizer for `MecanumDrive`.

> The direction of each motor is _independent_ of the localizer direction. **If you reverse a motor, it does not impact the encoder direction**, and if you reverse an encoder, it does not impact the motor direction. You will need to reverse the encoder _and_ the motor if you want to reverse the entire motor.
>
> If you wish to reverse some encoders on the `MecanumLocalizer`, you can access the default localizer with `getLocalizer()` and cast it to `MecanumLocalizer` and make modifications. Note this only works if no other localizer has been selected.
>
> ```java
> drive = new MecanumDrive(/* ... */); // Note: no withLocalizer() call so uses default MecanumLocalizer localizer
> MecanumLocalizer localizer = (MecanumLocalizer) drive.getLocalizer();
> localizer.leftFront.setDirection(/* ... */); // repeat for other three motors leftBack, rightBack, rightFront
> ```

</details>

<details>

<summary><h3>TankLocalizer (default for TankDrive)</h3></summary>

Uses the left and right sets of wheel encoders to localize the robot. Does not require localizer-specific parameters.

#### Using a TankLocalizer

Simply construct a `TankDrive` and ensure the encoders are plugged into the wheels. This is the default localizer for `TankDrive`.

> The direction of each motor is _independent_ of the localizer direction. **If you reverse a motor, it does not impact the encoder direction**, and if you reverse an encoder, it does not impact the motor direction. You will need to reverse the encoder _and_ the motor if you want to reverse the entire motor.
>
> If you wish to reverse some encoders on the `TankLocalizer`, you can access the default localizer with `getLocalizer()` and cast it to `TankLocalizer` and make modifications to each encoder list. Note this only works if no other localizer has been selected.
>
> ```java
> drive = new TankDrive(/* ... */); // Note: no withLocalizer() call so uses default MecanumLocalizer localizer
> TankLocalizer localizer = (TankLocalizer) drive.getLocalizer();
> // leftEncs and rightEncs are presented as List objects depending on the motors supplied to TankDrive
> localizer.leftEncs.get(0).setDirection(/* ... */); // first encoder on the left side
> localizer.rightEncs.get(0).setDirection(/* ... */); // first encoder on the right side
> localizer.leftEncs.forEach(e -> e.setDirection(/* ... */)); // can also optionally specify every encoder on a side using List functions
> ```

</details>

<details>
<summary><h3>ThreeWheelLocalizer</h3></summary>

Uses three dead wheels (two parallel, one perpendicular) to localize the robot. Offers faster loop times compared to the TwoWheelLocalizer. Uses an instance of `ThreeWheelLocalizer.Params` to define the `par0Ticks`, `par1Ticks`, and `perpXTicks` fields (found during Tuning).

<div align="center">
    <img src="https://github.com/user-attachments/assets/d6db6447-2910-43bd-ba9c-b361ea83e434" width="50%">
</div>

#### Using a ThreeWheelLocalizer

Call `withLocalizer` on your drive instance, using a `ThreeWheelLocalizer` instance.

This Localizer will rely on the `DriveModel` used in the main drive, a `ThreeWheelLocalizer.Params` object, and three `RawEncoder` dead wheels.

```java
// driveModel should already be defined as it is needed by your drive constructor ...

// Add this with your other params (DriveModel, MotionProfile, etc.)
ThreeWheelLocalizer.Params localizerParams = new ThreeWheelLocalizer.Params.Builder()
    // To be filled out later by the Tuning steps ...
    .build();

// Usage
drive = new Drive(...)
    .withLocalizer(new ThreeWheelLocalizer(driveModel, localizerParams, parLeft, parRight, perp));
```

</details>

<details>
<summary><h3>TwoWheelLocalizer</h3></summary>

Uses two dead wheels (one parallel, one perpendicular) plus the IMU to localize the robot. Uses an instance of `TwoWheelLocalizer.Params` to define the `parYTicks` and `perpXTicks` fields (found during Tuning).

<div align="center">
    <img src="https://github.com/user-attachments/assets/e9c3feed-cc0d-4f2a-9007-0a8efd8da987" width="50%" />
</div>

#### Using a TwoWheelLocalizer

Call `withLocalizer` on your drive instance, using a `TwoWheelLocalizer` instance.

This Localizer will rely on the `DriveModel` used in the main drive, a `TwoWheelLocalizer.Params` object, two `RawEncoder` dead wheels, and one `IMU`.

```java
// driveModel should already be defined as it is needed by your drive constructor ...

// Add this with your other params (DriveModel, MotionProfile, etc.)
TwoWheelLocalizer.Params localizerParams = new TwoWheelLocalizer.Params.Builder()
    // To be filled out later by the Tuning steps ...
    .build();

// Usage
drive = new Drive(...)
    .withLocalizer(new TwoWheelLocalizer(driveModel, localizerParams, par, perp, imu));
```

</details>

<details>
<summary><h3>goBILDA® Pinpoint Odometry Computer</h3></summary>

The Pinpoint computer delegates odometry calculations to a co-processor allowing much faster odometry accuracy. The tuning process for the Pinpoint is the same as tuning for `TwoWheelLocalizer`.

Uses two dead wheels (one parallel, one perpendicular) plus the Pinpoint IMU to localize. This makes the parameters for the `PinpointLocalizer` very similar to the `TwoWheelLocalizer`. The only difference is that the direction of wheels will also need to be set through this parameters object.

#### Using a PinpointLocalizer

Call `withLocalizer` on your drive instance, using a `PinpointLocalizer` instance.

This Localizer will rely on the `DriveModel` used in the main drive, a `PinpointLocalizer.Params` object, and one `GoBildaPinpointDriver` hardware object.

> To set the direction of your Pinpoint wheels, define them in the `PinpointLocalizer.Params` extension, which will be applied to the driver on localizer initialisation. **Do not set them directly on the `GoBildaPinpointDriver`** as tuning support will not work.

```java
// driveModel should already be defined as it is needed by your drive constructor ...

// Add this with your other params (DriveModel, MotionProfile, etc.)
// This should replace your TwoWheelLocalizer.Params if you're using one!
PinpointLocalizer.Params localizerParams = new PinpointLocalizer.Params.Builder()
        .setInitialParDirection(GoBildaPinpointDriver.EncoderDirection.REVERSED) // Set directions here!
        .setInitialPerpDirection(GoBildaPinpointDriver.EncoderDirection.FORWARD)
        // More to be filled out later by the Tuning steps ...
        .build();

// Usage
drive = new Drive(...)
    .withLocalizer(new PinpointLocalizer(driveModel, localizerParams, pinpoint));
```

</details>

<details>
<summary><h3>SparkFun Optical Tracking Odometry Sensor (OTOS)</h3></summary>

Uses a floor-mounted laser to track relative robot movements over field tiles, in combination with an internal IMU to localize. Uses an instance of `OTOSLocalizer.Params` with parameters found by Tuning.

#### Using an OTOSLocalizer

Call `withLocalizer` on your drive instance, using an `OTOSLocalizer` instance.

This Localizer will rely on a `OTOSLocalizer.Params` object, and one `SparkFunOTOS` hardware object.

```java
// Add this with your other params (DriveModel, MotionProfile, etc.)
OTOSLocalizer.Params localizerParams = new OTOSLocalizer.Params.Builder()
        // To be filled out later by the Tuning steps ...
        .build();

// Usage
drive = new Drive(...)
    .withLocalizer(new OTOSLocalizer(localizerParams, otos));
```

</details>

## Accumulators

There are four built-in accumulators in BunyipsLib.

`Accumulator` instances take constant small readings (pose deltas) from the `Localizer`, and performs some operation to keep track of these small deltas. This functionality is also known as an integrator. It is uncommon for users to use a non-default Accumulator and is not required to be set.

> [!NOTE]
> You may wonder, **what's the importance of an Accumulator?** An Accumulator allows you to set the global position of the robot at any time, irrespective of the chosen Localizer and track movement
> from a new origin. This behaviour is useful in relocalizing, such as AprilTag or "reasonable bounds" methods.

For tuning, leave your Accumulator as the default.

<details>
<summary><h3>Accumulator (default)</h3></summary>

Accumulates pose based on updates by the Localizer and performs no other changes.

Mathematically, the accumulator performs the operation:

```java
pose = pose + localizer.update();
```

where a localizer update is a small change in the position of the robot since the last hardware loop.

To use the Accumulator, no code is required. Do not call `withAccumulator` on your drive instance.

</details>

<details>
<summary><h3>AprilTagRelocalizingAccumulator</h3></summary>

Uses a configured `AprilTag` processor to relocalize the robot pose, internally uses Kalman filters to smoothen out and fuse readings.
Read more about this processor configuration in the [Vision](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Vision) section.

Mathematically, the `AprilTagRelocalizingAccumulator` functions the same as the `Accumulator`, but sets a new tracking origin when
a registered AprilTag is detected.

To use the `AprilTagRelocalizingAccumulator`, construct one and pass it to `withAccumulator`:

```java
// Set up Vision and and AprilTag processor here ... Review the Vision section of the Wiki

drive = new Drive(...)
    // Other Localizer setup goes here ...
    .withAccumulator(new AprilTagRelocalizingAccumulator(aprilTag));
```

Review the API docs of [`AprilTagRelocalizingAccumulator`](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.localization.accumulators/-april-tag-relocalizing-accumulator/index.html) to set Kalman gains or to use heading estimates from the tags.

</details>

<details>
<summary><h3>BoundedAccumulator</h3></summary>

By default, the Accumulator has no limit on what the robot pose can be. It is _not_ limited to the field dimensions.

`BoundedAccumulator` is the standard `Accumulator` with restrictions/clamps on where the robot pose can be.

By restricting the pose to the field, robots can relocalize by ramming into a wall until the pose estimate catches up.

To use the `BoundedAccumulator`, construct one and pass it to `withAccumulator`.
You will need to supply the robot radius (approximate distance from the center of the robot to the furthest edge) as the only constructor parameter:

```java
drive = new Drive(...)
    // Other Localizer setup goes here ...
    .withAccumulator(new BoundedAccumulator(Inches.of(9)));
```

By default, no zone restrictions are registered and functions exactly like a normal `Accumulator`.
Set them with `.withRestrictedAreas()` on the `BoundedAccumulator`, as shown:

```java
new BoundedAccumulator(Inches.of(9)).withRestrictedAreas(Field.MAX_BOUNDS)
```

There also exists season-specific obstructions, e.g. `.withRestrictedAreas(Field.Season.INTO_THE_DEEP)`, or you can supply your own `Rect` instance:

```java
new BoundedAccumulator(Inches.of(9)).withRestrictedAreas(new Rect(new Vector2d(-1, -1), new Vector2d(2, 2), Meters));
```

</details>

<details>
<summary><h3>PeriodicIMUAccumulator</h3></summary>

Periodically polls the IMU every time period you define to set the current pose heading of the robot to the IMU heading.

This is useful for relocalizing three-wheel odometry that may drift over time.

Note that this accumulator is useless if the REV Hub IMU is used as part of your localization to begin with (e.g. `TwoWheelLocalizer`, `MecanumLocalizer`).

To use the `PeriodicIMUAccumulator`, construct one and pass it to `withAccumulator`. The constructor will take in one `IMU` and the relocalization interval.

```java
drive = new Drive(...)
    // Other Localizer setup goes here ...
    .withAccumulator(new PeriodicIMUAccumulator(imu, Seconds.of(10)));
```

</details>

<details>
<summary><h3>CustomAccumulator</h3></summary>

A custom accumulator based on user instruction is available for special implementations of accumulation.

This accumulator is intended for advanced users only.

To use it, extend `CustomAccumulator` and supply it into `withAccumulator`.

The `CustomAccumulator` has access to special methods that call on the root `Accumulator`, if you wish.
You can mutate the fields `pose` and `velocity` to set the final accumulator readings.

Ensure to register any accumulators you use inside your `CustomAccumulator` with `register()`.
To run the base accumulation, call `internalAccumulate(twist)`. This will update `pose` and `velocity` with what the `Accumulator` would initially do.

```java
// An anonymous class can also be used as shown here
drive = new Drive(...)
    // Other localizer setup here ...
    .withAccumulator(new CustomAccumulator() {
        @Override
        public void accumulate(@NonNull Twist2dDual<Time> twist) {
            internalAccumulate(twist); // Update pose and velocity by the Localizer
            pose = new Pose2d(pose.position, getExternalHeading()); // E.g. using some other heading source
            // E.g. advanced actions
            if (velocity.linearVel.norm() > 10) {
                // Does something in the Accumulator if the robot is moving faster than 10 inches per second
            }
        }
    });
```

</details>

# Tuning

Tuning is the most significant step when using RoadRunner. Tuning allows the correct coefficients to be selected for feedforward, feedback, and localization controls. As of RoadRunner v1.0.0, the tuning process has been simplified down to several regressions, eliminating the need for the overly complex tuning process of older versions. The official docs for tuning is located at https://rr.brott.dev/docs/v1-0/tuning/.

> [!TIP]
> Many of the tuning procedures requires the use of FtcDashboard. Various OpModes throughout the tuning process will expose static properties that will appear under the Configuration tab. If you change some of these values for derived tuning OpModes, you may need to reinitialise the respective OpMode. Review FtcDashboard in the [IO](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/IO) section.

To begin tuning, create a new class that extends [`RoadRunnerTuningOpMode`](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.roadrunner.tuning/-road-runner-tuning-op-mode/index.html). You will be given access to one method override, which should return the `RoadRunnerDrive` instance you wish to tune.

> [!IMPORTANT]
> If you are using a custom Accumulator, switch it back to the default by temporarily commenting it out! Accumulators other than the default are not useful in the tuning process and can cause your tuning to be inaccurate or wrong. Ensure to set the Localizer you wish to use.

A template you can use is shown here for `RobotConfig` class users:

```java
package org.firstinspires.ftc.teamcode;

import androidx.annotation.NonNull;

import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

import au.edu.sa.mbhs.studentrobotics.bunyipslib.roadrunner.RoadRunnerDrive;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.roadrunner.tuning.RoadRunnerTuningOpMode;

@TeleOp(name = "RoadRunner Tuning")
public class RoadRunnerTuning extends RoadRunnerTuningOpMode {
    @NonNull
    @Override
    protected RoadRunnerDrive getDrive() {
        // TODO: Ensure to switch out `Robot` for your RobotConfig class
        Robot robot = new Robot(); // Assuming @RobotConfig.AutoInit is not being used
        robot.init();
        return robot.drive; // Assumes `robot.drive` is exposing a tunable RoadRunnerDrive using a standard Accumulator, with Localizer configured
    }
}
```

When you run the OpMode, you will be greeted by a `TelemetryMenu` to select a Tuning OpMode. Use Gamepad 1 to select an OpMode using d-pad up, d-pad down, and A to select. This choice is remembered by a static variable and auto-selected when play is pressed, so if you hover over an OpMode, it will execute when the play button is pressed.

RoadRunner tuning can now begin. If applicable to your robot (denoted by brackets after the step), run the OpMode in the title and follow the instructions under each section sequentially until you reach the bottom. The goal is to fill in all the coefficients for the `DriveModel`, `MotionProfile`, `Mecanum` or `TankGains`, and any other Localizer coefficients. **These coefficients should be built into one cumulative object per constants class, and defined locally wherever your drive is defined to pass them in as arguments (such as in RobotConfig).**

# `HardwareTester` (optional)

###### Goal: Hardware sanity check

Use the BunyipsLib-integrated Hardware Tester OpMode to ensure motors and dead-wheels are configured and counting correctly.

If you would like to reverse an encoder, it can be done on the internal encoder object (if using `RawEncoder`), or on the `Encoder` object
by `Motor`. You can also reverse the entire motor with `setDirection()`.

Remember for Pinpoint devices you will need to reverse the direction on the `PinpointLocalizer.Params` object!

> [!TIP]
> HardwareTester is powerful and supports most devices! Get into the habit of using it and pairing multi-motor/servo controls with FtcDashboard through the Enable Dashboard controls.

> [!NOTE]
> The direction of each Encoder is independent of the DcMotorEx it’s created with. Changing the direction of an Encoder has no effect on the direction of its associated DcMotorEx (and vice versa).

# SparkFun Optical Tracking Odometry Sensor (OTOS only)

If you are using a SparkFun OTOS, follow these tuning steps. Otherwise, ignore and continue to the next section.

> [!NOTE]
> The tuning scalars and offsets presented here should be culminated into a single `OTOSLocalizer.Params` object to pass into the localizer.

#### `OTOSAngularScalarTuner` (OTOS only)

Press START and rotate the robot 10 times (3600 degrees) in place.
Once you are done, copy the angular scalar displayed by telemetry to your `Params` object for the `OTOSLocalizer`.

```java
OTOSLocalizer.Params params = new OTOSLocalizer.Params.Builder()
    .setAngularScalar(...) // Raw scalar from the tuner
    .setMeasuredAngularScalar(Degrees.of(...), Radians.of(...)) // Alternative which computes the rotation ratio for you
    .build();
```

> [!NOTE]
> Calling the `set` method on scalar parameters will take the average between all previous `set` calls. This means you can tune multiple times and repeatedly call `set` on the relevant Params field and internally an arithmetic average will be used between all values. This ensures maximum accuracy.

#### `OTOSLinearScalarTuner` (OTOS only)

Press START and push the robot forward a known distance (e.g. **next to a tape measure**).
Once you are done, record the "Uncorrected Distance Traveled X" value and compute the linear scalar by dividing by the distance travelled in inches. You can alternatively use the Params object which supports conversion between different units via `setMeasuredLinearScalar`.

```java
OTOSLocalizer.Params params = new OTOSLocalizer.Params.Builder()
    .setMeasuredLinearScalar(Meters.of(...), Inches.of(...)) // Recommended
    .setLinearScalar(measured / actual) // Raw scalar from the tuner
    .build();
```

#### `OTOSHeadingOffsetTuner` (OTOS only)

> [!NOTE]
> Ignore the prompt from the tuner to copy the value you get into the `OTOSLocalizer`. It should go into the `Params` object.

Place the side of the robot against a field wall and press START, then push the robot forward a known distance.
Once you are done, set the angular argument of the OTOS offset to the displayed "Heading Offset" value.

```java
OTOSLocalizer.Params params = new OTOSLocalizer.Params.Builder()
    .setAngularOffset(Radians.of(...)) // Recommended way which internally constructs a Pose2D segment by segment,
                                       // Note you can also use degrees which may be clearer and is also given to you with the tuner.
    .setOffset(new SparkFunOTOS.Pose2D(x, y, ...)) // You can either construct a big Pose2D yourself or use the above method
    .build();
```

#### `OTOSPositionOffsetTuner` (OTOS only)

> [!NOTE]
> Ignore the prompt from the tuner to copy the value you get into the `OTOSLocalizer`. It should go into the `Params` object.

Place the robot in the corner of two field walls and press START,
then rotate the robot 180 degrees and push it back into the corner.
Then copy the displayed "X Offset" and "Y Offset" values as your X and Y offsets.

```java
OTOSLocalizer.Params params = new OTOSLocalizer.Params.Builder()
    .setForwardOffset(Inches.of(...)) // Recommended
    .setLeftOffset(Inches.of(...))
    .setOffset(new SparkFunOTOS.Pose2D(..., ..., h)) // You can either construct a big Pose2D yourself or use the above methods
    .build();
```

> [!NOTE]
> The position and angular offsets can be measured yourself! These are empirical ways of doing it, and you can do them yourself if you simply measure distances to your robot's centre and calculate the rotation relative to forward on your robot. The only tuners which are "required" are the scalar tuners.

# `MecanumDirectionDebugger` (mecanum only)

###### Goal: Ensure Mecanum wheels are configured correctly

This test is the RoadRunner-equivalent of performing a HardwareTester test. This will ensure your wheel directions are correct.
The OpMode uses the following button mappings:

```
/**
 * Xbox/PS4 Button - Motor
 *   X / ▢         - Front Left
 *   Y / Δ         - Front Right
 *   B / O         - Rear  Right
 *   A / X         - Rear  Left
 *                                    The buttons are mapped to match the wheels spatially if you
 *                                    were to rotate the gamepad 45deg°. x/square is the front left
 *                    ________        and each button corresponds to the wheel as you go clockwise
 *                   / ______ \
 *     ------------.-'   _  '-..+              Front of Bot
 *              /   _  ( Y )  _  \                  ^
 *             |  ( X )  _  ( B ) |     Front Left   \    Front Right
 *        ___  '.      ( A )     /|       Wheel       \      Wheel
 *      .'    '.    '-._____.-'  .'       (x/▢)        \     (Y/Δ)
 *     |       |                 |                      \
 *      '.___.' '.               |          Rear Left    \   Rear Right
 *               '.             /             Wheel       \    Wheel
 *                \.          .'              (A/X)        \   (B/O)
 *                  \________/
 */
```

> [!CAUTION]
> Pressing a button will run the corresponding motor. Ensure the space around the robot is clear.

Reverse any motors running in the wrong direction with `setDirection(...)`, and do the same for corresponding drive encoders as well.

# `DeadWheelDirectionDebugger` (dead wheels only)

###### Goal: ensure dead wheel directions are configured correctly

Run DeadWheelDirectionDebugger and manually spin the dead-wheels on your robot, either by hand or by pushing the robot.

As the robot moves left, parallel deadwheel tick readings should remain relatively stationary, and the perpendicular readings should _increase_.

As the robot moves forward, parallel deadwheel tick readings should _increase_, while the perpendicular readings should remain relatively stationary.

Reverse any dead wheels in the wrong direction with `setDirection(...)` on the `RawEncoder` instances.

# `ForwardPushTest` (all minus OTOS)

###### Goal: determine `DriveModel` field `inPerTick` empirically

You will need a tape measure.

Place the robot on the tiles with plenty of room in front. Square the robot up with the tape measure and make note of its starting position.

Run ForwardPushTest and then slowly push or pull the robot straight until the end of the tape measure. If you start your tape measure at the front of the robot, push the robot until the front of the robot moves to the end of the tape measure. This means you should measure center-to-center, front-to-front, etc.

Make sure the wheels don’t slip! The motors should spin freely. Record the “ticks traveled” from telemetry before stopping the OpMode. 

Without moving the robot, record also the forward distance traveled on the tiles in inches. Call `setInPerTick()` and set it to the real distance _in inches_ traveled divided by the ticks traveled.

> [!NOTE]
> If using an OTOS, set `inPerTick` to 1 and record all tick values as inches, as the OTOS reports position in inches.

A DriveModel builder is used to set the `inPerTick` field. **Make sure you use decimals when dividing, e.g. `.setInPerTick(100.0 / 12345)`.**

```java
DriveModel driveModel = new DriveModel.Builder()
        // ...
        .setInPerTick(distIn / ticksTravelled)
        // Alternative methods of setting inPerTick (not recommended, as a raw decimal inPerTick value is required for later tuning):
        // .setDistPerTick(Inches.of(distIn), ticksTravelled)
        // .setComputedInPerTick(tpr, gearRatio, wheelDiameter)
        .build();
```

> [!NOTE]
> If your robot is too light to do a ForwardPushTest (encoder slip), you can use a temporary computed value for `inPerTick` using the `setComputedInPerTick` method attached to the `DriveModel` builder.

# `LateralPushTest` (mecanum with drive encoders only)

###### Goal: determine `DriveModel` field `lateralInPerTick` empirically

This routine is simply a version of `ForwardPushTest` that measures leftward motion instead of forward motion.

Set the robot up as before, slowly push it left, and set `lateralInPerTick` to the distance divided by ticks. The value you get should be positive.

Supply this value to the `DriveModel` builder in `setLateralInPerTick`/`DistPerTick`:

```java
DriveModel driveModel = new DriveModel.Builder()
        // ...
        .setLateralInPerTick(distIn / ticksTravelled)
        .build();
```

You can use the same utility methods from previously for setting custom unit per ticks, but do note a raw decimal `lateralInPerTick` value for these parameters is required for tuning later.

The measured value includes the inevitable strafing slip (previous versions compensated for this explicitly with `lateralMultiplier`), so you should expect it to be smaller than `inPerTick` by a modest amount.

> [!TIP]
> FtcDashboard is now going to be used hereon in the tuning process. Reviewing the IO section for FtcDashboard is strongly recommended if not done already.

# `ForwardRampLogger` (dead wheels only)

###### Goal: determine `MotionProfile` fields `kS` and `kV` empirically

This routine slowly increases the forward power given to the robot and measures the forward velocity over time to calculate the static and velocity feedforward parameters (kS and kV, respectively). By default, the power will increase by 0.1 each second until it reaches 0.9.

Place your robot on flat tiles with as much distance in front of it as possible.

> [!CAUTION]
> The robot will begin moving forward automatically when the OpMode is started.

Start the OpMode and **press stop immediately when the robot nears the edge of the field.** Don’t expect anything to be displayed in telemetry. All data collected is saved to a file for further analysis.

> [!WARNING]
> This OpMode does not terminate on its own, so be sure to press STOP when there is no more room! The longer the logger runs for, the more accurate the regression will be.

Once you finish, connect your computer to the RC wireless network using [these instructions](http://ftc-docs.firstinspires.org/programming_resources/shared/program_and_manage_network/Connecting-a-Laptop-to-the-Program-%26-Manage-Network.html).

-   If you have a Control Hub, navigate to http://192.168.43.1:8080/tuning/forward-ramp.html.
-   If you have a RC phone, navigate to http://192.168.49.1:8080/tuning/forward-ramp.html.

Control Hub URLs will be used in further links for brevity.

You should see a page that looks like this:

<div align="center">
    <img src="https://github.com/user-attachments/assets/13ca30a2-23e1-4f5f-9d43-12f741613591" width="50%" />
</div>
<br>

Click the “Latest” button, and you should see a graph appear:

<div align="center">
    <img src="https://github.com/user-attachments/assets/324a3058-8426-4a03-8697-16cfad4ee895" width="50%" />
</div>
<br>

The gray points are the measurements made by the tuner, and the red line is the line of best fit. Its from this line that the feedforward parameters will be extracted. In fact, you can see preliminary values for kS and kV already displayed above. But those estimates are limited by the presence of outliers. You can see that the red line doesn’t quite fit the trend. Let’s help the algorithm out by manually filtering out outlier points.

First, click and drag to select a rectangular region of the plot:

<div align="center">
    <img src="https://github.com/user-attachments/assets/77563933-8ca7-415e-86e1-00ed915ba1c6" width="50%" />
</div>
<br>

Then to remove those points, press the “e” key or the “exclude” button above. The selection box will disappear, and the points will turn a lighter gray. After repeating this process as many times as necessary, you should end up with a plot like this:

<div align="center">
    <img src="https://github.com/user-attachments/assets/b12e0292-6043-48f3-b402-8756cdac8ce6" width="50%" />
</div>
<br>
If you mess up and accidentally exclude non-outlier points, select them and press “i” or click the include button to bring them back into the calculation.
<br>

Set these `kS` and `kV` values as copied from the webpage into your `MotionProfile`:

```java
MotionProfile motionProfile = new MotionProfile.Builder()
        .setKv(...)
        .setKs(...)
        .build();
```

# `LateralRampLogger` (mecanum with dead wheels only)

###### Goal: determine `DriveModel` field `lateralInPerTick` empirically

If all is configured correctly, the logger OpMode will move the robot to the left, increasing in speed as it goes (similar to `ForwardRampLogger`).

> [!CAUTION]
> The robot will begin moving left automatically when the OpMode is started.

Stop it at any point, keeping in mind that longer runs will collect more data.

When you’re done, go to http://192.168.43.1:8080/tuning/lateral-ramp.html and click the “Latest” button. Use data filtering techniques from previously. The slope reported is `lateralInPerTick`, set through `DriveModel` `setLateralInPerTick()`. **Lateral in-per-tick should not be negative. Check your encoder and motor directions.**

You will need to paste a decimal version of your `inPerTick`, as well as your `kV` and `kA` to see the graph. Press "update" when you input these values.

```java
DriveModel driveModel = new DriveModel.Builder()
        // ...
        .setLateralInPerTick(lateralInPerTick)
        .build();
```

> [!IMPORTANT]
> A multiplicative factor alone unfortunately doesn’t adequately capture the strafing behavior of most robots. It’s common to see a plot with a plateau in the beginning:<div align="center"><img src="https://github.com/user-attachments/assets/a0c80375-9a0e-47c1-93dd-89a112cb6d76" width="50%" /></div>
> There’s nothing much to be done about the poor fit during tuning. Future versions of Road Runner may change the strafing model to get a better fit (progress will be tracked on [this issue](https://github.com/acmerobotics/road-runner-ftc/issues/4)).

# `AngularRampLogger` (all)

This routine is very similar to the last except that it rotates in place instead of moving forward. Run it in the same fashion you would run a `ForwardRampLogger` or `LateralRampLogger`, with the added benefit the robot should not crash since it will rotate instead.

> [!CAUTION]
> The robot will begin rotating anti-clockwise at increasing speed when the OpMode is started.

The longer the logger is run, the more accurate data will be collected. Run for about 30 seconds. After running the logger, follow the below specific instructions based on your localization method:

## Drive Encoders or OTOS

###### Goal: determine `DriveModel` field `trackWidthTicks` and `MotionProfile` fields `kS` and `kV` empirically

Go to http://192.168.43.1:8080/tuning/drive-encoder-angular-ramp.html and click the “Latest” button. Use the instructions from the `ForwardRampLogger` analysis to get `kS`, `kV` from the the “Ramp Regression” plot.

Then use the same outlier-exclusion technique on the “Track Width Regression” and call `setTrackWidthTicks()` on `DriveModel` to the “track width” value when you’re finished.

```java
DriveModel driveModel = new DriveModel.Builder()
        // ...
        .setTrackWidthTicks(trackWidthTicks)
        .build();
```

## Dead Wheels

###### Goal: determine `DriveModel` field `trackWidthTicks` and odometry `Params` fields (`perpXTicks`, etc.) empirically

Go to http://192.168.43.1:8080/tuning/dead-wheel-angular-ramp.html and click the “Latest” button. Copy the kS and kV values from ForwardRampLogger into the appropriate boxes and click the “update” button.

Use the instructions from the `ForwardRampLogger` analysis to fill in `setTrackWidthTicks()` in `DriveModel` and the wheel position in your localizer `Params` object.

***There should be multiple plots. Scroll down to make sure you don’t miss any.***

> [!NOTE]
> Sometimes, during dead wheel tuning, the pod position graphs can appear very noisy. <div align="center"><img src="https://github.com/user-attachments/assets/e463b488-062d-43d8-98c9-6c511f3a31a6" width="75%" /></div>
>
> This is an observation that does not have a simple fix. You can either manually calculate the position of the wheel (using `inPerTick` and doing some math to work out the ticks position), or you can tune again after adjusting `POWER_PER_SEC` and `POWER_MAX` to new values on FtcDashboard and attempting to get a better regression.
>
> Alternate solutions also include moving the dead wheel to a different position on the robot and trying again.

```java
DriveModel driveModel = new DriveModel.Builder()
        // ...
        .setTrackWidthTicks(trackWidthTicks)
        .build();

// For three-wheel
ThreeWheelLocalizer.Params localiserParams = new ThreeWheelLocalizer.Params.Builder()
        .setPar0YTicks(par0Ticks)
        .setPar1YTicks(par1Ticks)
        .setPerpXTicks(perpXTicks)
        .build();

// For two-wheel
TwoWheelLocalizer.Params localiserParams = new TwoWheelLocalizer.Params.Builder()
        .setParYTicks(parYTicks)
        .setPerpXTicks(perpXTicks)
        .build()

// For Pinpoint
PinpointLocalizer.Params localiserParams = new PinpointLocalizer.Params.Builder()
        // ...
        .setParYTicks(parYTicks)
        .setPerpXTicks(perpXTicks)
        .build()
```

> [!IMPORTANT]
> To get an accurate `trackWidthTicks` value, you need accurate values for `kS` and `kV`.

# `LocalizationTest` (all)

###### Goal: verify robot localization

Ensure to build your code to the robot before proceeding.

Running the LocalizationTest, you should be able to control the robot using Gamepad 1.

Use FtcDashboard to ensure the robot is tracking relatively accurately, the red line that extends from the robot on the field represents the measured velocity.

**Rotation issue warning**

Rotating the robot should produce on-the-spot rotation (not a circular path of large radius). For dead wheels, the tick position values for the pods are inaccurate (`parYTicks`, `perpXTicks`) when circular movement occurs during fixed rotation. Ensure to confirm, by manual calculation, that the results you have for your pod positions are reasonable.
* You should expect `parYTicks` to be positive if the parallel deadwheel is on the left side of the robot and vice versa.
* You should expect `perpXTicks` to be positive if the perpendicular deadwheel is on the front side of the robot and vice versa.

Some values are not accurate from the tuners and may need manual adjustment.

If you haven't used FtcDashboard, review it [here](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/IO#ftcdashboard), and switch to "Field" view using the dropdown in the top right.

> [!WARNING]
> If your localization on the dashboard is very inaccurate, restart the tuning steps and verify your hardware is configured properly!
>
> Note that the lateral movement of the robot is non-linear depending on speed, so this value may never actually converge to a perfect strafing model. This issue may be corrected in a later version of RoadRunner.

# `ManualFeedforwardTuner` (all)

###### Goal: fine-tune `MotionProfile` fields `kS`, `kV`, and adding in `kA`

This routine repeatedly drives forward and back (by default) 72 inches (3 field tiles), giving you an opportunity to finalise the feedforward parameters. This distance can be adjusted by modifying the value `ManualFeedforwardTuner.DISTANCE` in inches.

> [!CAUTION]
> When this OpMode is started, the robot will autonomously drive forward and backwards.
>
> At this point, the robot still has no feedback and may drift over many cycles. Pressing Y/Δ (Xbox/PS4) will pause the tuning process and enter driver override, enabling Gamepad 1 to drive the robot to correct the position. Pressing B/O (Xbox/PS4) will return to the tuning process.

To adjust the feedforward components on the dashboard, under the Configuration tab adjust the "[RR] Tuning Parameters" subsection fields `tuningMotionProfile_kS`, `tuningMotionProfile_kV`, and `tuningMotionProfile_kA` entries. A refresh of the page while the OpMode is active may be required if these fields are null or not visible.

Open FTC Dashboard by navigating to http://192.168.43.1:8080/dash. Run the OpMode, and graph `vref` against `v0`.

Set `kA` to a small value like `0.0000001` and slowly increase it by a factor of ten until it starts affecting the plot. Try to make the two lines in chart as close together as possible.

> [!WARNING]
> Your tuning graph should plateau (flatten) at the top and bottom of the vref lines. An example of an ***improper*** vref graph is shown:<div align="center"><img src="https://github.com/user-attachments/assets/9f3ceff1-1808-47e6-bc23-c0704b4192c1" width="40%" /></div><br>
> In this case, **increase DISTANCE of ManualFeedforwardTuner in FtcDashboard or decrease your robot `maxWheelVel`**, to ensure a trapezoidal plateau is followed.

> [!IMPORTANT]
> If you see bumps on your graph when the robot is decelerating, as shown below, this is normal. <div align="center"><img src="https://github.com/user-attachments/assets/f0674c4f-5c82-44d3-ba3a-5b52c83df1f1" width="35%" /></div><br>
> This issue is caused by a fundamental hardware issue in the robot hubs that cannot be resolved. There is not much you can do about these bumps, so you can ignore them and tune the rest of the graph as best as you can.

# `ManualFeedbackTuner` (all)

###### Goal: tune the `MecanumGains`/`TankGains` coefficients

This routine also goes back and forth (by default) 64 inches (2.7 field tiles), but using combined feedforward and feedback.
This distance can be adjusted by modifying the value `ManualFeedbackTuner.DISTANCE` in inches.

> [!CAUTION]
> When this OpMode is started, the robot will autonomously drive forward and backwards.

Use this opportunity to tune the feedforward parameters of your trajectory following controller.

> [!TIP]
> If the robot goes off course, you can take over control by holding down the right bumper. Releasing will start following a straight line trajectory from the current robot pose forward.

Follow the instructions depending on your drive:

## MecanumDrive

There are two gains for each travel direction (forward, lateral, heading). The first (“position gain”) is like the proportional term of a position PID, and the second (“velocity gain”) is like the derivative term of a position PID. Here are some tips:

-   Focus on tuning one parameter at a time.
-   Start by setting a small value like 1 and adjust from there.
-   Nudge the robot to introduce disturbances and watch them be corrected.
-   Skip the velocity gains unless you know what you’re doing.

These fields can be tuned on the dashboard under "[RR] Tuning Parameters" > `tuningMecanumGains_XXX`.

> [!NOTE]
> A browser page refresh may be required if you only see null fields for the Mecanum gains. The TankGains fields should remain null.

## TankDrive

The two Ramsete gains shouldn’t need much tuning. According to the [FRC Docs](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/trajectories/ramsete.html), “Larger values of `bBar` make convergence more aggressive like a proportional term whereas larger values of `zeta` provide more damping in the response.”

These fields can be tuned on the dashboard under "[RR] Tuning Parameters" > `tuningTankGains_XXX`.

> [!NOTE]
> A browser page refresh may be required if you only see null fields for the tank gains. The MecanumGains fields should remain null.

# `SplineTest` (all, optional)

###### Goal: verify complete tuning process

This routine follows a basic spline from the centre of the field to the tile on the far left wall. This step verifies all steps of tuning.

> [!IMPORTANT]
> The Spline Test is simply a normal trajectory! You can test your own trajectories and get straight into Autonomous if you'd like if this path is implausible.

**You're all done!** Ensure the values for tuning are saved to the robot configuration. If you make any major hardware changes to the robot, including weight changes, tuning may have to be done again. Tuning is a process that gets faster the more you do it, so get used to it.

# Adjusting Robot Constraints

After configuring and tuning your robot, you should set up the suitable constraints. These are exposed as fields on `MotionProfile`, and include setting your maximum default velocity and acceleration constraints. An object below shows the setting of new defaults.

```java
MotionProfile motionProfile = new MotionProfile.Builder()
        // .setKv(...)
        // .setKs(...)
        // .setKa(...)
        .setMaxWheelVel(FieldTilesPerSecond.of(2))
        .setMinProfileAccel(FieldTilesPerSecondPerSecond.of(-4))
        .setMaxProfileAccel(FieldTilesPerSecondPerSecond.of(8))
        .setMaxAngVel(DegreesPerSecond.of(180))
        .setMaxAngAccel(DegreesPerSecondPerSecond.of(270))
        .build();
```

> [!TIP]
> Using the `LocalizationTest` can assist in determining the maximum constraints of your robot, by looking at the PoseVelocity2d field that shows up in telemetry. All reported geometry units are in inches.

The base defaults for RoadRunner are a max velocity of 40 in/s, symmetric accel limit of 30 in/s, max angular velocity of 170 deg/s, and max angular acceleration of 180 deg/s.

# Extra Mecanum Options

For the `MecanumDrive`, some additional options exist due to holonomic properties and since the Mecanum drive is the most commonly used drive. Further configurations may exist for future drives, but is up to the [Release cycle](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki#release-cycle).

## Path follower mode

###### Implements https://rr.brott.dev/docs/v1-0/guides/path-following/

To switch the paradigm from a time-based follower to a displacement trajectory follower, which will set the target to the closest point on the path (similar to Pure Pursuit), you can add an additional parameter to the `MecanumGains` object.

```java
MecanumGains mecanumGains = new MecanumGains.Builder()
        // ...
        .setPathFollowing(true)
        .build();
```

All built trajectories will now follow the displacement follower, which may provide faster pushing towards the goal rather than performing a full motion profile per standard RoadRunner. You can review more about this mode on the official docs linked above.

## Error thresholds

###### Implements https://rr.brott.dev/docs/v1-0/guides/extra-correction/

Road Runner uses feedback control while following trajectories to correct for disturbances and end up in the desired final pose.
However, the correction timing may be insufficient, as the feedback controllers may not have enough time to correct. Holonomic drivebases have the option of running the feedback controllers for some additional time after a trajectory has ended, to ensure the end pose is met.

By default, BunyipsLib will allocate 0.5 seconds of extra stabilisation time, allowing a maximum error of 2 inches and 1 degree for stabilisation. There is an extra velocity cutoff where stabilisation will only propagate for velocities under 0.5 in/s and 5 deg/s.

You can set your own error thresholding by passing an instance of `ErrorThresholds` into the MecanumDrive `withErrorThresholds`, as shown:

```java
drive = new MecanumDrive(/* ... */)
       .withLocalizer(/* ... */)
       .withAccumulator(/* ... */)
       .withErrorThresholds(new ErrorThresholds(
               Seconds.of(1), // stabilisation timeout buffer
               Inches.of(1), // max translational error
               InchesPerSecond.of(0.1), // min translational vel consideration threshold
               Degrees.of(0.5), // max angular error
               DegreesPerSecond.of(2) // min angular vel consideration threshold
       ));
```

> [!TIP]
> To disable extra error thresholding, you can use `.withErrorThresholds(ErrorThresholds.NONE)`

You can review more about this correction on the official docs linked above.

## Auto-hold

###### Automatically holds the last pose through feedback controllers as a default task

Utilising the power of the BunyipsLib default task system, a default "Hold Last Pose" task can be auto-scheduled whenever no trajectory is running. This ensures your robot can correct for disturbances even if no RoadRunner trajectory is running.

By default, RoadRunner trajectories are the only time RoadRunner can correct, so if your robot gets pushed while executing a different task it will not correct.

This auto-hold behaviour can be conveniently enabled through the `MecanumGains` object (or you can schedule the default task `MecanumDrive.HoldLastPoseTask` yourself).

```java
MecanumGains mecanumGains = new MecanumGains.Builder()
        // ...
        .setPoseHolding(true)
        .build();
```

# Task Builder

Now that your robot is fully configured and ready to go, creating trajectories and making them into Task instances is the next step.

## Construction

In order to construct a trajectory, a `TaskBuilder` instance is used. This instance can be accessed through any RoadRunner drive using the `makeTrajectory` method.

The following commands use a builder pattern to construct a RoadRunner path. The methods elaborated here can be combined to form full trajectories. References found throughout this section come from the [Cookbook](https://cookbook.dairy.foundation/roadrunner_10/complete_trajectorybuilder_reference.html), with additions to include the unit system of BunyipsLib.

> [!TIP]
> See the accompanying API documentation for this builder [here](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.roadrunner/-task-builder/index.html).

### Unit system

All builder methods support BunyipsLib units, to allow for units other than the inch and radian to be used. These are optional parameters - passing in regular parameters as per the standard RoadRunner `TrajectoryBuilder` will work for most of the old methods (most examples shown in the [Complete Reference Guide](https://cookbook.dairy.foundation/roadrunner_10/complete_trajectorybuilder_reference.html) work as-is). Kotlin users using the builder may need to pass in hints to the parameters if using implicit arguments (e.g. `Vector2d(0, 0), heading = PI / 2`)

> [!IMPORTANT]
> The major changes made to the BunyipsLib task builder vs. the standard RoadRunner one is that the BunyipsLib one provides unit overloads and delegates constraints to builder settings (explained below), and some methods that take in instances of `Pose2d` now have extra overloads for `Vector2d` and `Double`, as `Pose2d` instances cannot be unit converted and must be in inches + radians.

All references here will use the unit system - implicit construction without units assumes inches and radians as per standard RoadRunner.

### Constraints changes

Since there are now many overloads required for a unit system, the parameters to pass in new velocity and acceleration constraints has been moved back into two builder methods, `setVelConstraints` and `setAccelConstraints` (also `reset` methods to revert to default).

These work the same as they did in RoadRunner 0.5.6. By setting constraints, all future builder calls will now respect those constraints, as shown:

```java
drive.makeTrajectory()
        .setVelConstraints(Vel.ofMax(5, InchesPerSecond))
        // builder instructions here will respect 5 inches per second max velocity, default ang vel
        .setAccelConstraints(Accel.ofMax(2, InchesPerSecondPerSecond).andMin(-2, InchesPerSecondPerSecond))
        // builder instructions here will respect 5 in/s PLUS plus-minus 2 in/s/s accel constraints, default ang vel+accel
        .resetVelConstraints()
        .resetAccelConstraints()
        // back to default constraints
```

> [!TIP]
> The `Vel` and `Accel` utility classes can assist with making constraints. Custom constraints can also be made as per [this](https://rr.brott.dev/docs/v1-0/guides/variable-constraints/#custom-constraints) section of the official docs (in units of inches).

## Theory

> [!TIP]
> Read the below theory pages from the official documentation to make efficient and continuous trajectories.

### Continuity

Please review the guide page on trajectory continuity via the official RoadRunner docs, linked below.

**https://rr.brott.dev/docs/v1-0/guides/continuity/**

### Tangents

Please review the guide page on trajectory tangents via the official RoadRunner docs, linked below.

**https://rr.brott.dev/docs/v1-0/guides/tangents/**

## Builder methods

### `waitFor(Double, Time)` and `waitSeconds(Double)`

Suspends the trajectory and waits for the inputted amount of time before continuing.

> [!CAUTION]
> Ensure that you are using `waitFor`/`waitSeconds` and not `wait()`. All Java objects have a `wait()` function which causes the current thread to wait until another thread invokes a `notify()` or `notifyAll()` method. See further details in the [Oracle JavaDoc](<https://docs.oracle.com/javase/7/docs/api/java/lang/Object.html#wait()>). We don't care for this function, but it does show up as a suggestion.

### `turn(Double, Angle)`

Turns the robot +angle counter-clockwise by the specified angle. This is a delta operation, so calling `turn(90, Degrees)` twice will turn the robot a full 180 degrees at the end of its trajectory.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees) // starts at 0,0 facing 30 degrees CCW
        .turn(-30, Degrees) // 30 degrees CW
        .waitFor(5, Seconds) // Robot will wait 5 seconds before continuing
        .turn(30, Degrees) // 30 degrees CCW
        .addTask(); // result below
```

https://github.com/user-attachments/assets/6e4d2f0a-c5ac-4071-a709-851086d89c39

### `turnTo(Double, Angle)`

Turns the robot to the specified angle. This is a global operation, so calling `turnTo(90, Degrees)` twice will turn the robot to 90 degrees and then by 0 degrees as it is already at 90 degrees.

> [!IMPORTANT]
> By default, the robot will turn in the shortest direction to the specified heading. For 180-degree turns, this is ambiguous, so you can add or subtract a very small value (`+ 1.0e-6`) to flip the direction. This seems cursed, but it is the best method.

```java
// implicit unit demonstration
drive.makeTrajectory(new Pose2d(0, 0, Math.PI / 6)) // both can be omitted as they are already inches and radians, so we can use Pose2d
        .turnTo(Math.PI / 2) // radians is the default unit so the type can be omitted
        .turnTo(Math.PI / 6) // 30 degrees in radians
        .addTask(); // result below
```

https://github.com/user-attachments/assets/b407b6b5-5976-4dc6-863a-d91582f01308

### `setTangent(Double, Angle)`

Sets the path tangent to use for the next builder instructions. This allows the next called methods on the builder to be run at arbitrary tangents.

A path tangent is the heading at which the path runs. The robot heading is instead the heading of the robot at the time, which can be discontinuous with the path tangent. For example, if a robot ran a spline while facing backwards, the path tangent would be 180 degrees desynchronised from the robot heading.

> [!IMPORTANT]
> Path tangents are essential in ensuring continuity and smooth paths. Without tangent modification, your robot will stop and start along the full trajectory, as the mathematical model of Hermite splines cannot have discontinuities.

### `setReversed(Boolean)`

Flips the trajectory path direction to traverse it backwards instead of forwards. Useful for splines that should be run with the robot
running in reverse. Without running in reverse, spline trajectories will attempt to keep tangent and can cause inefficient hooks to form on your trajectory, as shown below:

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees)
        .splineTo(new Vector2d(-48, -24), Inches, -90, Degrees)
        .splineTo(new Vector2d(-48, 0), Inches, 180, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/fd7ec15b-aa17-4759-b51a-0a349bfba38a

These can be corrected for by using `setReversed`, as shown:

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees)
        .setReversed(true)
        .splineTo(new Vector2d(-48, -24), Inches, -90, Degrees) // this spline will run backwards
        .setReversed(false)
        .splineTo(new Vector2d(-48, 0), Inches, 180, Degrees) // continue forward
        .addTask(); // result below
```

https://github.com/user-attachments/assets/a827a711-2aaa-42d4-a957-a14f823b4854

### `strafeTo(Vector2d, Distance)` and `strafeToConstantHeading(Vector2d, Distance)`

Moves to the specified coordinates while maintaining heading. `strafeTo` and `strafeToConstantHeading` are equivalent methods.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees)
        .strafeTo(new Vector2d(2, -2), FieldTiles) // 1 field tile is 24 inches
        .addTask(); // result below
```

https://github.com/user-attachments/assets/2cfb01bb-f3d3-411f-82a3-f980867daff4

### `strafeToLinearHeading(Vector2d, Distance, Double, Angle)`

Moves to the specified coordinates while linearly interpolating heading between the current heading and specified target heading. Linear interpolation refers to constantly incrementing towards the target angle.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees)
        .strafeToLinearHeading(new Vector2d(36, -36), Inches, 180, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/780f1369-dbdf-4ea8-871d-c8e88e7562e3

### `strafeToSplineHeading(Vector2d, Distance, Double, Angle)`

Moves to the specified coordinates while spline interpolating heading between the current heading and specified target heading. Spline
interpolation refers to incrementing towards the angle in a curved fashion.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees)
        .strafeToSplineHeading(new Vector2d(36, -36), Inches, 180, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/cd105a64-47c7-4887-8989-79d79c917dbb

### `lineToX(Double, Distance)` and `lineToXConstantHeading(Double, Distance)`

Moves to the specified X coordinate in the direction of the robot's heading (straight line). `lineToX` and `lineToXConstantHeading` are equivalent methods.

> [!WARNING]
> It is highly recommended to use a `strafeTo` with an X component rather than a `lineToX`! This is because if the heading is perpendicular to the robot is travelling, `lineToX` will throw an exception will be thrown as it is no longer orthogonal.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees)
        .lineToX(48, Inches)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/eac8be77-42a0-4af1-a485-85ac5142fa02

### `lineToY(Double, Distance)` and `lineToYConstantHeading(Double, Distance)`

Moves to the specified Y coordinate in the direction of the robot's heading (straight line). `lineToY` and `lineToYConstantHeading` are equivalent methods.

> [!WARNING]
> It is highly recommended to use a `strafeTo` with a Y component rather than a `lineToY`! This is because if the heading is perpendicular to the robot is travelling, `lineToY` will throw an exception will be thrown as it is no longer orthogonal.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 30, Degrees)
        .lineToY(36, Inches)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/0068c884-3e3c-481c-bdff-89fd7bf6bb32

### `splineTo(Vector2d, Distance, Double, Angle)`

Moves to the specified coordinates in a spline path while following a tangential heading interpolator.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 90, Degrees)
        .splineTo(new Vector2d(48, 48), Inches, 90, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/29774687-48fa-4087-b41e-fecd58536544

### `splineTo(Vector2d, Distance, Double, Angle)` with tangent

Follows the spline while maintaining the tangent heading.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 90, Degrees)
        .setTangent(0, Degrees) // spline heading is at 0 degrees
        .splineTo(new Vector2d(48, 48), Inches, 90, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/34f5eb1b-ac76-4de2-af46-d9c0b479d838

### `splineToConstantHeading(Vector2d, Distance, Double, Angle)`

Moves to the specified coordinates in a spline path while keeping the robot heading constant. Changing the shape of the spline can be done by adjusting the last angle parameter (tangent).

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 90, Degrees)
        .setTangent(0, Degrees)
        .splineToConstantHeading(new Vector2d(48, 48), Inches, 90, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/4c723ba4-77da-4b69-8d04-e91dd9e9c17c

### `splineToLinearHeading(Vector2d, Distance, Double, Angle)`

Moves to the specified coordinates in a spline path while linearly interpolating robot heading separately. Changing the shape of the spline can be done by adjusting the last angle parameter (tangent). The second angle adjusts the linear interpolation target of the robot heading.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 90, Degrees)
        .setTangent(0, Degrees)
        .splineToLinearHeading(new Vector2d(48, 48), Inches, 0, Degrees, 90, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/4de15d21-602f-450b-9033-ce5542b0a211

### `splineToSplineHeading(Vector2d, Distance, Double, Angle)`

Moves to the specified coordinates in a spline path while spline interpolating robot heading separately. Changing the shape of the spline can be done by adjusting the last angle parameter (tangent). The second angle adjusts the spline interpolation target of the robot heading.

```java
drive.makeTrajectory(new Vector2d(0, 0), Inches, 90, Degrees)
        .setTangent(0, Degrees)
        .splineToSplineHeading(new Vector2d(48, 48), Inches, 0, Degrees, 90, Degrees)
        .addTask(); // result below
```

https://github.com/user-attachments/assets/a2996379-dcf0-4d09-bd0b-7a49ebbfa0dd

> Note: asymmetric deacceleration is not displayed in this specific visualisation; `splineToSplineHeading` does not impact this

## Integrating with tasks

Once your trajectory has been built using the builder methods above, there are a few more builder and finalising methods you can use to transform this into a `Task` to use. The `Action` system of RoadRunner has been transformed into the `Task` system of BunyipsLib.

### 1. `withTimeout(Measure<Time>)`

This method manually sets the timeout of the constructed task group. By default, this timeout is set to the trajectory time (if using timed trajectories), or is infinite if you're using the path follower.

### 2. `withName(String)`

This method sets the name of the trajectory to show up in telemetry and other places. By default, this will be a description of the trajectory segments, which could get long and messy! Making names for your trajectories can help provide more concise telemetry.

### 3. `build()`

This method returns the built trajectory as an `ActionTask`. This `Task` functions as any other task. The built task is attached to the `BunyipsSubsystem` it was built on.

### 4. `withPriority(AutonomousBunyipsOpMode.TaskPriority)`

For AutonomousBunyipsOpMode, you can mention where the `addTask()` call will add the trajectory in the queue. This functions equivaneltly to the `addFirst`, and `addLast` methods of AutonomousBunyipsOpMode.

### 5. `addTask()`

This method is a utility that will auto-build the trajectory and attempt to add it to the `AutonomousBunyipsOpMode` task queue statically. This reduces the need to call `add(drive.makeTrajectory().build())`, although if used in composition with other tasks, `build()` will still need to be used (see below). This method throws an exception if not used in the context of an AutonomousBunyipsOpMode.

## Chaining trajectories

In AutonomousBunyipsOpMode, trajectories often have to be chained among other tasks. For example, running two tasks at the same time with a drive instance can be accomplished with:

```java
add(
    new ParallelTaskGroup(
        drive.makeTrajectory(/* ... */)
            // ...
            .build(),
        new OtherTask()
    )
)
```

or more concisely with the `Task` utility:

```java
add(drive.makeTrajectory(/* ... */)
        // ...
        .build()
        .with(new OtherTask()));
```

functioning as any other task would in the BunyipsLib `Task` system.

Trajectories can also be composed with other `Action` or `Task` instances to run at specific events, similar to composing them into a Parallel/Sequential TaskGroup as shown above. The methods are built into the `TaskBuilder` and include:

### `stopAndAdd(Action)` and `stopAndAdd(InstantFunction)`

Stops the current trajectory and queues an Action or Task to run next after the previous trajectory instruction.

### `afterDisp(Double, Distance, Action)` and `afterDisp(Double, Distance, InstantFunction)`

Schedules an Action/Task or function to execute in parallel starting at a displacement after the previous trajectory instruction. The
action start is clamped to the span of the current trajectory.

### `afterTime(Double, Time, Action)` and `afterTime(Double, Time, InstantFunction)`

Schedules an Action/Task or function to execute in parallel starting at an interval after the previous trajectory instruction.

> [!TIP]
> Either the builder pattern or manual composition into tasks are valid ways of performing this sort of parallelization, but do note the RoadRunner approach may cause issues with parallel hardware writes as the concurrency protections are not available.

Sometimes, capturing the end pose of each spliced trajectory may be desired. This pose may be needed in two separate tasks between other robot actions, and there are two main ways of doing this.

### Built-in `fresh()` method

The `fresh()` method can be called on a `TaskBuilder` to return a new instance of a builder that is situated at the endpoint of the current builder, as shown:

```java
TaskBuilder one = drive.makeTrajectory(new Pose2d(0, 0, 0))
        // ...
        .lineToX(10);

add(one.build()); // runs from (0,0,0) to (10,0,0)

one.fresh() // starts at (10, 0, 0)
        .lineToY(10)
        .addTask(); // runs from (10,0,0) to (10,10,0)
```

### Splicing using a `RefCell<Pose2d>`

Sometimes, calling fresh and manually managing builders is not ideal, especially if there are many nested/grouped tasks involved and you don't want to rearrange your code structure. You can optionally use a `RefCell<Pose2d>` from Dairy which will store the end spliced pose inside of it when the trajectory is built.

You must define your own `RefCell`, then pass it into `build()` or `addTask()` for it to be filled. Chaining trajectories can be done with the same `RefCell`.

```java
RefCell<Pose2d> last = Ref.of(new Pose2d(0, 0, 0)); // initial pose

drive.makeTrajectory(last.get())
        .lineToX(10)
        .addTask(last); // saves last spliced pose (10,0,0) to last

drive.makeTrajectory(last.get()) // last.get() returns Pose2d(10,0,0)
        .lineToY(10)
        .addTask(last); // runs from (10,0,0) to (10,10,0)

// last.get() now returns Pose2d(10,10,0)
```

# Pose Mapping

###### Implements https://rr.brott.dev/docs/v1-0/guides/pose-mapping/

In many seasons of FTC, the field is often a reflection or other transformation depending on what alliance the robot is located. This leads to two trajectories - often with the same coordinates but some inverted - to be developed.

A pose map can alleviate the trouble of adjusting coordinates for mirrored or otherwise mappable trajectories.
To use one, simply pass an extra argument into the `makeTrajectory` method on your RoadRunner drive.

The PoseMap is especially useful in combination with the AutonomousBunyipsOpMode `selectedOpMode` used on a `StartingConfiguration`, as shown:

```java
// in the context of AutonomousBunyipsOpMode onReady
StartingConfiguration.Position startingPosition = (StartingConfiguration.Position) selectedOpMode.require();

PoseMap poseMap = startingPosition.isBlue() ? new SymmetricPoseMap() : new IdentityPoseMap();
drive.makeTrajectory(initialPose, poseMap)
    // trajectory here will be flipped depending on the selected alliance
    .addTask();
```

> [!TIP]
> There are three built-in PoseMaps, being the `IdentityPoseMap` (default), the `SymmetricPoseMap`, and `MirroredPoseMap`. The IdentityPoseMap performs no mapping, and is the default implicit option. The SymmetricPoseMap flips the alliance side rotationally, for fields such as the INTO THE DEEP field, while the MirroredPoseMap reflects over the alliance axis, such as the CENTERSTAGE field.

## Implicit pose maps

If using an implicit `makeTrajectory()` call (no pose argument) and you provide a PoseMap (`makeTrajectory(poseMap)`), an additional operation will be performed to doubly transform the pose to maintain global coordinates. This will pass the current pose of the robot into the pose mapping, then again when it is actually mapped to return to the original pose.

> [!NOTE]
> If your PoseMap is not self-invertible, such that mapping the mapped pose does not return the original pose, this operation will fail. The default three provided PoseMaps are self-invertible.

If you wish to map the pose anyways, explicitly pass the pose parameter (the used parameter in an implicit calling is `Storage.memory().lastKnownPosition`).

> [!IMPORTANT]
>_Why does this happen?_ When an implicit call to makeTrajectory() is made, it is assumed that the current pose of the robot at the time of calling will be used. As such, performing a PoseMap on this current pose will discard the fact that the current pose does not need to be mapped, and will cause unexpected behaviour.

You can review more about how the pose map impacts the coordinates on the official docs linked above.

# Tips and Troubleshooting

### 1. When I run a trajectory, the robot races off into a random direction!

This can be due to a few problems, the most common offender is **failing to set the initial pose of the robot**. By default, the robot pose is situated at (x=0,y=0,r=0), the center of the field.

```java
// ❌ Initial pose not set, the robot will use feedback controllers to aggressively correct forward-left then return back to the origin
drive.makeTrajectory(new Pose2d(30, 30, 0))
    .strafeTo(new Vector2d(0, 0))
    .addTask();
```

Instead, use the `setPose` method to update the Accumulator first. If you're using a StartingConfiguration, this is as simple as setting the pose to the result of `.toFieldPose()`, then using an implicit `makeTrajectory()` call.

```java
// ✅ Initial pose is set, the robot will travel backwards and right in a continuous motion
Pose2d initial = new Pose2d(30, 30, 0);
drive.setPose(initial);
drive.makeTrajectory(initial) // initial parameter can actually be omitted here as it is known implicitly
    .strafeTo(new Vector2d(0, 0))
    .addTask();
```

> [!TIP]
> Always use FtcDashboard and the Field view to see what the robot is attempting. The blue circle when a trajectory is active indicates where the robot thinks it is, and the green circle is what the robot is trying to do.

### 2. The implicit constructor makes a trajectory from where the robot was initially, not where it is now!

The implicit `makeTrajectory()` call will capture the current pose of the robot **at the time the trajectory is created.**

> [!CAUTION]
> This also applies to not deferred calls of `getPose()`, and any other method!
>
> This is due to the fundamental non-blocking execution of the initialisation block. **Extreme care must be taken** to know what value your variables will be at the time they are called if they are not in a lambda function (deferred).

This means if you call `makeTrajectory()` implicitly expecting the start point to be the current position of the robot at the time the trajectory is run or the last endpoint from the last trajectory, _**this is incorrect.**_

This is not ideal, and there are two ways this problem can be solved:

#### Solution 1. Pass a pose to the builder

This is the proper way to resolve this problem, as the implicit pose is far too stale to use if you experience this problem.

You can review **splicing poses using a `RefCell` between builders in the above section** (recommended if you don't know the pose but do have control over the builders), or you can simply supply the start yourself.
Solution 2 offers a solution if knowing the current pose is not possible.

#### Solution 2. Use a task deferral

It is much more recommended to use Solution 1 when dealing with pose splicing, however, you can use a `DynamicTask` (or the `defer` method of `AutonomousBunyipsOpMode` or `Task`) if desired to start the trajectory from the robot's current position.

> [!WARNING]
> Task deferrals are tasks that are built at runtime, so the trajectory is not evaluated until the task is run. However, this approach may induce noticeable lag in your trajectories, as they need to build at runtime which can take some milliseconds.

A deferral makes the value for lastKnownPosition correct to be the position of the robot, as the trajectory is evaluated with the last pose being set. An example is provided below for an `AutonomousBunyipsOpMode`.

```java
defer(() -> robot.drive.makeTrajectory() // initial pose will now be the current position of the robot when the task is run
               // ...
               .build()); // this DeferredTask is added to the queue and will build the task when it is run
```

Deferrals are also useful for other applications, such as making trajectories that are dependent on runtime information, such as the TEAM PROP from CENTERSTAGE.

Always view your trajectories on FtcDashboard Field view to ensure they are properly constructed.

###### Credit for materials on this page goes to the creators of RoadRunner at ACME Robotics (https://rr.brott.dev/), and the resources at https://learnroadrunner.com/!
