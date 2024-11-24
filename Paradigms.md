A paradigm is a design pattern used to standardise operations. In BunyipsLib, several paradigms have been fused, created, and integrated to provide a high-level interface for programmers. The three main paradigms are the OpMode, Task system, and Subsystems.
# OpMode
The OpMode is an abstract class provided by the SDK which may be implemented to run user code. In BunyipsLib, the abstract class to use is a `BunyipsOpMode`, which is an abstract extension of the `OpMode` that provides various built-in features as discussed in other sections. This chain of inheritance is essential to understand when looking at OpMode interactions with subsystems and components.
The general structure of a `BunyipsOpMode` contains init and active loop sections, which will run initialisation code once when the INIT button is pressed, and loop the active loop contents continuously after START is pressed.
```java
import au.edu.sa.mbhs.studentrobotics.bunyipslib.BunyipsOpMode;

public class MyOpMode extends BunyipsOpMode {
    @Override
    protected void onInit() {
        // Runs once when the INIT button is pressed
    }

    @Override
    protected void activeLoop() {
        // Runs continuously after START is pressed
    }
}
```
For Autonomous, a separate extension is used called `AutonomousBunyipsOpMode`, which extends `BunyipsOpMode` but instead implemements a queue for the Task system, as detailed below.

# The Task and Command System
# Robot Subsystems
>[!NOTE]
>Various subsystems are built into BunyipsLib! Review the [Subsystems](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Subsystems) article before beginning the process of determining which subsystems you wish to create or use.
