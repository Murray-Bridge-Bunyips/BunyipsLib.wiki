[![BunyipsLib](https://github.com/Murray-Bridge-Bunyips/.github/blob/main/bunyipslib_banner.png)](https://github.com/Murray-Bridge-Bunyips/BunyipsLib)
[![GitHub Release](https://img.shields.io/github/v/release/Murray-Bridge-Bunyips/BunyipsLib?color=darkgreen&label=latest%20release)](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/releases/latest)
[![Recommended FTC SDK version](https://img.shields.io/static/v1?label=sdk%20version&message=See%20README&color=c76114)](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/blob/master/README.md)
[![View Changelog](https://img.shields.io/static/v1?label=changelog&message=View&color=informational)](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/blob/master/CHANGELOG.md)

**Welcome to the BunyipsLib wiki!**

**BunyipsLib** is an FTC (FIRST® Tech Challenge) custom library created by the MBHS Student Robotics Club to simplify and reuse common code components for robot operation, especially in the context of multi-bot repositories.

BunyipsLib has functions and classes created for subsystems, tasks, vision, deadwheels, command-based programming, Autonomous, RoadRunner v1.0, and is constantly being updated with new functionality. BunyipsLib takes inspiration from libraries such as WPILib, FTCLib, and RoadRunner, and tries to centralise these features into readable, reusable modules.

If you're reading this, you're probably either
* A new programmer in the MBHS Student Robotics Club
* A different team interested in using or researching BunyipsLib
* Mr Heath

This wiki is designed to help you get BunyipsLib up and running and provide documentation on some of the library's most vital parts. You'll find examples, core method documentation, robot setup, and more!

>[!IMPORTANT]
>The wiki is not exhaustive in terms of all BunyipsLib features. The best way to learn about the extended functionality of the library is through the API documentation, which can be viewed directly in your IDE or at https://bunyipslib.api.bubner.me/.

Regardless of your use case, we hope BunyipsLib will meet your every need—unless you're Mr Heath, in which case I hope this confuses you.

***

For how to **install BunyipsLib**, go [here](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Installation).

To **start learning** about BunyipsLib, start by reviewing the [Paradigms](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Paradigms), or looking at [somewhere to start](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki#somewhere-to-start) for rookies.

If you're a more **advanced Java/Kotlin programmer**, go [here](https://bunyipslib.api.bubner.me/) to read the accompanying API documentation.

You can navigate this wiki with the sidebar to access examples, tutorials, and information about BunyipsLib. Note that all examples and code throughout this wiki will be written in Java. Several Kotlin-friendly integrations and extension functions are available in BunyipsLib. You may wish to review [BunyipsFTC](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC) or API docs for examples.

***

## Prerequisites
While BunyipsLib is designed to support you on your FTC programming journey, it is assumed that you know the syntax of Java (Kotlin is optional) and the basic operations of the FTC SDK in Blocks or Java. This includes the hardware classes such as `DcMotor`, `Servo`, the OpMode lifecycle, and the general gist of using the base SDK, as it will also be required for BunyipsLib OpModes.
>[!TIP]
>You can learn more about the base features of the FTC SDK with [Learn Java For FTC](https://raw.githubusercontent.com/alan412/LearnJavaForFTC/master/LearnJavaForFTC.pdf) and the [FTC documentation](https://ftc-docs.firstinspires.org/en/latest/).

This wiki will cover more advanced features, such as vision, odometry, Autonomous, control systems, and provide an essential guide to using our library. BunyipsLib is built around the SDK, so it's important you have a baseline idea of how OpModes work—even just in Blocks—before using our abstractions.

Without this prerequisite, it will feel like learning calculus before you can count.

## Somewhere to start?
Particularly for MBHS Student Robotics Club members, an introductory guide for BunyipsLib has been created to assist in the setup and basic TeleOp phase of using BunyipsLib in the context of the [BunyipsFTC](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC/) project.

It serves as a beginner-friendly templated guide into getting started.

You can find it at: **https://bunyipslib-for-rookies.wiki.bubner.me/**

## Release cycle
The release cycle of BunyipsLib follows a variant of semantic versioning, where changes are reflected by the change in numbering to the version. Features and other integrations to our library are based on what we need as a team, and while it does not include every possible built-in subsystem or feature for every conceivable robot component, it makes it so that BunyipsLib has many new features being integrated to fit our club needs.

BunyipsLib is expected to work up until the [2027 control systems migration](https://www.firstinspires.org/sites/default/files/uploads/resource_library/frc/frc-ftc-RFP-2027-robot-controller.pdf), where new paradigms will replace the entire FTC control system (new "Mobile Robot Controller"). It may be the case after the 2027 migration, WPILib or another powerful library will take place and provide the features BunyipsLib provides today.

## Core ethos
Many teams resort to other libraries to build highly effective OpModes. With many robots we built among our teams, we found a lot of the code we used was very repetitive, effectively rehashing the same components and subsystems. We also noticed many solutions offered by libraries, such as RoadRunner, were designed to be one-use. Static constants that apply to one robot, requiring multiple codebases to manage various teams. Design patterns that were highly one-and-done. For most teams, this is fine, but we wanted to do better.

Pre-BunyipsLib, we ended up making a folder between our robots, called `common`, which started at the roots of a catch-all exception handler. Before the modern stack trace popup, OpModes would crash into an EMERGENCY STOP state, requiring a full restart to recover from a user exception. Using these utilities helped us develop faster, removing some variables that slowed us down in the limited time we had to test the software.

Eventually, functionality within these common functions evolved into an ecosystem of functions, all linking with one another. We decided to create BunyipsLib as a complete library of general capabilities and powers the general goals for what BunyipsLib is.

### 1. Common ground
BunyipsLib takes heavy inspiration from accredited libraries such as WPILib, RoadRunner, and FTCLib. The features available in these libraries are very powerful and allow teams to create advanced OpModes. We often needed to access multiple features between libraries simultaneously, with limited common ground for interop. BunyipsLib was designed to make a common ground for these library features by abstracting over the OpMode and providing all of these features as components and utility methods.

### 2. "Mindstorms Level" of Ease
RoadRunner, the command-based paradigm, and vision systems are complex topics for new programmers. We wanted to develop utilities that document and wrap around these functions to provide easy ways to build code similar to LEGO Mindstorms. In BunyipsLib, telling a robot to rotate by 90 degrees in an Autonomous is as simple as:
```java
drive.makeTrajectory()
    .turn(90, Degrees)
    .addTask();
```
whereas binding a button to do something in TeleOp can be accomplished in whichever paradigm is most comfortable to the programmer.
```java
// Command-based
driver().whenPressed(Controls.X)
    .run(drive.tasks.stop());

// Procedural
if (gamepad1.getDebounced(Controls.X)) {
   drive.stop();
}
```
All BunyipsLib-written OpModes should be easy to read, where anyone can look at the code without comments and know exactly what the robot will do.

### 3. Education & Learning
BunyipsLib doesn't aspire to be the world's latest and greatest FTC library. Teams always prioritise whatever works for them, and BunyipsLib works for us. Our homebrewed software solutions have been designed entirely by students, and we hope that BunyipsLib can lower the learning curve associated with lower-level computer science and mathematical concepts.

By designing BunyipsLib, we tackle the issue of prerequisites when using other libraries by allowing BunyipsLib to be a documentation-rich, common-ground integrated system that assists FTC programming in small modules and utilities.

At the end of the day, BunyipsLib has been designed to teach various concepts and applications of programming, which may be the catalyst required to elevate teams into using advanced FTC Java, whether it be for code references and ideas or to use the library.