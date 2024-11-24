BunyipsLib has various built-in subsystems to assist in robot code creation. Some of these subsystems are required to use features such as RoadRunner, while other subsystems model common subsystems. Subsystems can also be internally composed (childed) through the `delegate()` method. This page will go over the general plug-n-play `BunyipsSubsystem` instances available as part of BunyipsLib.

The accompanying method documentation is available on every subsystem, which includes all the relevant methods for the `with`/`set` calls used to configure a subsystem. Be sure to read over them if you are planning on using this subsystem, as these methods may be the main ways to configure behaviours.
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
// See RoadRunner section for more information on driveMode, motionProfile, IMU, and mecanumGains parameters,
// as well as configuring the localizer and accumulator using withLocalizer and withAccumulator.
MecanumDrive mecanumDrive = new MecanumDrive(driveModel, motionProfile, mecanumGains, hw.fl, hw.bl, hw.br, hw.fr, hw.lazyImu, hardwareMap.voltageSensor);
TankDrive tankDrive = new TankDrive(driveModel, motionProfile, tankGains, Arrays.asList(hw.fl, hw.bl), Arrays.asList(hw.fr, hw.br), hw.lazyImu, hardwareMap.voltageSensor);
```
