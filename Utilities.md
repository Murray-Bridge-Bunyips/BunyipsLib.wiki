BunyipsLib has many utilities to accelerate the developer experience. This article is dedicated to some of the most common utilities in place.

>[!NOTE]
>This list of utilities is not exhaustive! There are many more utilities available throughout BunyipsLib that can be best found by searching the codebase or [API documentation](https://murray-bridge-bunyips.github.io/BunyipsLib/).

# Unit system
# HTML and `Text`
# Catch-all exception handler
# Logcat
# Memory
# Filters
# External programs
Several external programs exist that accompany BunyipsLib to accelerate development. These programs are forked to be compatible with BunyipsLib syntax and paradigms, described here in order of usefulness:
## [RoadRunner MeepMeep Path Visualiser](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/blob/ccb8e378e5a5ea48c6b801581efeb8de9d631976/MeepMeep/src/main/java/au/edu/sa/mbhs/studentrobotics/bunyipslib/roadrunner/meepmeep/MeepMeepRunner.java)
>From https://github.com/acmerobotics/MeepMeep

A built-in tool integrated directly into BunyipsLib is the MeepMeep Path Visualiser for RoadRunner.
It is equipped with the same utilities from BunyipsLib, including the `TaskBuilder` and unit system. Review the `MeepMeepRunner` file in the MeepMeep subdirectory of BunyipsLib for more instructions on how to use MeepMeep, exclude it from git, and build visualised trajectories.
<div align="center">
<img src="https://github.com/user-attachments/assets/164bbd64-8cea-43a4-9e7f-3142681bc29b" width="60%" />
</div>

>[!TIP]
>Pressing `CTRL+C` with MeepMeep open will copy the currently hovered coordinate on the field (in inches) to the clipboard!

## [RoadRunner Path Generator](https://github.com/Murray-Bridge-Bunyips/BunyipsLib_RRPathGen/releases/latest)
>From https://github.com/Jarhead20/RRPathGen

An external jar file that can be used for sketching out RoadRunner trajectories is BunyipsLib RRPathGen.
Providing BunyipsLib-friendly syntax on generation, auto-export, and being fully compatible with RoadRunner v1.0, this fork allows you to make rough trajectories and visualise points on the field, visualising in the FTC coordinate system (inches and degrees) and exporting to `FieldTiles`, `Inches`, or `Centimeters` with `Degrees`. This is especially useful for tuning existing waypoints.
<div align="center">
<img src="https://github.com/user-attachments/assets/fa4a9294-de39-4968-9e30-030b9fabe86f" width="80%" />
</div>

This fork can be downloaded from [here](https://github.com/Murray-Bridge-Bunyips/BunyipsLib_RRPathGen/releases/latest).

## [Virtual Robot](https://github.com/Murray-Bridge-Bunyips/BunyipsLib_VirtualRobot/tree/master)
>From https://github.com/Beta8397/virtual_robot

Used for sanity tests of BunyipsLib and robot operation, a virtual robot is available through [this repository](https://github.com/Murray-Bridge-Bunyips/BunyipsLib_VirtualRobot). It is a stripped-down version of BunyipsLib that works with RoadRunner v1.0, allowing you to sanity check OpMode behaviour without needing a robot.
<div align="center">
<img src="https://github.com/user-attachments/assets/4980738d-0b1a-4e4c-8507-ecbda52ab91a" width="80%" />
</div>

Instructions on how to port over later versions of BunyipsLib are available in [this README](https://github.com/Murray-Bridge-Bunyips/BunyipsLib_VirtualRobot/blob/master/TeamCode/src/au/edu/sa/mbhs/studentrobotics/readme.md). This is usually done through the IntelliJ Patch system whenever new changes to main BunyipsLib are made.