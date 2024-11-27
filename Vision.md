Vision is a key component of FTC challenges, often reserved for the most advanced operations a team can perform. BunyipsLib provides an easy framework and integrated processors to create and manage vision systems, which also integrate smoothly into the core paradigms.

# Schema
## [Vision](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-vision/index.html)
`Vision` is a `BunyipsSubsystem` that manages the propagation of vision `Processor` instances. It is responsible for starting up, shutting down, and otherwise managing an internal `VisionPortal` that can be configured and used as a general BunyipsLib subsystem.

`Vision` also exposes a utility that allows the `SwitchableVisionSender` to be activated, allowing streaming of any vision processor to FtcDashboard with a single line of code.

Review the API docs for Vision (linked above) to see all the available methods for managing processor instances.

## [Processor](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-processor/index.html)
The `Processor` is the key part of the Vision system, and represents a `VisionProcessor` from the SDK. It exposes OpenCV methods for you to use, as well as providing utilities for camera dimensions, a bitmap for FtcDashboard, and a system for data throughput using a generic type.

A `VisionData` derivative is returned by all processors in the `getData` method, which are lists of data classes that are periodically updated as the processor instance is updated. A flowchart is provided to show this connection.

<div align="center">
    <img src="https://github.com/user-attachments/assets/4fb42a1c-638b-4845-9230-26645af9eb8d" width="80%" />
</div>
<br>

Processors are abstract and are extended into general-purpose processors. BunyipsLib has a few integrated processors that provide all the vision processing you would ever need (see below section) as a simple component you instantiate.

## [SwitchableVisionSender](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-switchable-vision-sender/index.html)
The SwitchableVisionSender is used internally by the Vision instance through the preview methods to stream a camera feed to the dashboard.
It can be used manually, however, it is designed to run on another thread and due care is advised if you choose to do this manually. The `Threads` utility is used by `Vision` internally to provide the streaming service.

Multiple instances of `Vision` are supported by the SwitchableVisionSender, and all registered processors and vision instances can be dynamically updated by index via an FtcDashboard configuration field.

# Processors
There are various integrated OpenCV processors to assist in the creation of OpModes. This includes all integrated vision pipelines to the SDK, such as AprilTag, and basic colour processing. The ColourThreshold is the BunyipsLib upgraded version of the basic colour locator.

## [AprilTag](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision.processors/-april-tag/index.html)
## Colour Processing
### [ColourThreshold](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision.processors/-colour-threshold/index.html)
>[!TIP]
>Integrated vision processors pre-calibrated for the INTO THE DEEP and CENTERSTAGE seasons are available in the `vision.processors` package.
#### [MultiColourThreshold](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision.processors/-multi-colour-threshold/index.html)
#### [ColourTunerOpMode](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-colour-tuner-op-mode/index.html)
### [ColourLocator](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision.processors/-colour-locator/index.html)
### [ColourSensor](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision.processors/-colour-sensor/index.html)

# Applications