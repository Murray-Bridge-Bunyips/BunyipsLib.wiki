Vision is a key component of FTC challenges, often reserved for the most advanced operations a team can perform. BunyipsLib provides an easy framework and integrated processors to create and manage vision systems, which also integrate smoothly into the core paradigms.

# Schema
## [Vision](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-vision/index.html)
`Vision` is a `BunyipsSubsystem` that manages the propagation of vision `Processor` instances. It is responsible for starting up, shutting down, and otherwise managing an internal `VisionPortal` that can be configured and used as a general BunyipsLib subsystem.

`Vision` also exposes a utility that allows the `SwitchableVisionSender` to be activated, allowing streaming of any vision processor to FtcDashboard with a single line of code.

Review the API docs for Vision (linked above) to see all the available methods for managing processor instances.

## [Processor](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-processor/index.html)

## [SwitchableVisionSender](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.vision/-switchable-vision-sender/index.html)

# Vision processors
## AprilTag
## OpenCV
### ColourThreshold
>[!TIP]
>Integrated vision processors pre-calibrated for the INTO THE DEEP and CENTERSTAGE seasons are available in the `vision.processors` package.
#### MultiColourThreshold
#### ColourTunerOpMode
### ColourLocator
### ColourSensor