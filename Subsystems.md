BunyipsLib has various built-in subsystems to assist in robot code creation. Some of these subsystems are required to use features such as RoadRunner, while other subsystems model common subsystems. Subsystems can also be internally composed (childed) through the `delegate()` method. This page will go over the general plug-n-play `BunyipsSubsystem` instances available as part of BunyipsLib.

The accompanying method documentation is available on every subsystem, which includes all the relevant methods for the `with`/`set` calls used to configure a subsystem. Be sure to read over them if you are planning on using this subsystem, as these methods may be the main ways to configure behaviours.
# Drive subsystems
Drive subsystems are special subsystems that implement the `Moveable` interface. A flowchart is provided below to indicate the relationship the drive subsystems have with the other forms of drivebase interaction, such as localization and accumulation. Further details of the specific implementations are covered in the [RoadRunner](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/RoadRunner) section.
<div align="center">
    <img src="https://github.com/user-attachments/assets/b3a7ff44-1ec8-4b36-8cc3-80a2e8107c65" width="75%" />
</div>
<br>

Localizer instances record pose deltas, passing them into an Accumulator which tallies up all pose deltas, exposed as part of the Localizable interface which is a subset of the Moveable interface. The Moveable interface exposes an additional method, `setPower()`, to set a target velocity vector.

## SimpleMecanumDrive
## MecanumDrive
## SimpleTankDrive
## TankDrive