>[!IMPORTANT]
>Be sure you have a RobotConfig set up! You may read [this](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Robot-Configuration) page to learn how to make such a file. You will also want to be familiar with the [Paradigms](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Paradigms) and [Subsystems](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Subsystems) used in these examples.

The most vital component of a BunyipsLib OpMode is the abstract OpMode variant that is chosen. Various OpMode abstractions exist for different purposes, but all pool towards the same ideas. Instead of extending a LinearOpMode, you choose from a variant that suits your application the best. Below is a table of the three OpModes bases used in competition.
| OpMode variant | Extends      | Purpose | Use cases |
| -------------- | -------      | ------- | --------- |
| BunyipsOpMode  | LinearOpMode | All-use utility-driven OpMode | Any, primarily procedural TeleOp
| AutonomousBunyipsOpMode | BunyipsOpMode | Autonomous with a built-in task queue system | Autonomous OpModes
| CommandBasedBunyipsOpMode | BunyipsOpMode | Integrated with the `Scheduler`, allows built-in command-based paradigms | TeleOp w/ commands

There also exists some utility abstract OpModes that can be used but are not designed for competition.
| OpMode variant | Extends      | Purpose | Use cases |
| -------------- | -------      | ------- | --------- |
| ColourTunerOpMode | BunyipsOpMode | Live dashboard tuning of `ColourThreshold` vision processors | Debugging colour thresholds using a gamepad |
| RoadRunnerTuningOpMode | LinearOpMode | Uses a telemetry menu to select from the various RoadRunner 0.5 tuning OpModes | RoadRunner tuning from one OpMode only

# Creating a simple TeleOp
To demonstrate the connection between subsystems and OpMode interactions, a simple TeleOp will be created based on the example *hardware-only* robot configuration on the [configuration page](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Robot-Configuration). There are a few different ways of creating a TeleOp with BunyipsLib, primarily **Iterative** and **Command-based** TeleOp. Information labelling the technical differences and changes to utilities between these paradigms is located in the [Scheduling](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Scheduling) section.

>[!NOTE]
>These examples use a RobotConfig that uses the hardware-only approach. By using a subsystem approach, you don't have to declare any subsystems at the OpMode level, and you simply have to call `robot.subsystem` to access these subsystems after the config has been initialised. A hardware-only approach is used here to highlight subsystem interaction.

## Iterative TeleOp
The iterative TeleOp is the simplest form and is fairly self-explanatory. Most input/output reactionary code is handled with minimal levels of abstraction.
```java
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

import au.edu.sa.mbhs.studentrobotics.bunyipslib.BunyipsOpMode;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.DualServos;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.HoldableActuator;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.drive.SimpleMecanumDrive;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.transforms.Controls;

/**
 * A basic TeleOp that doesn't use command-based functions.
 * This is modelled after the basic robot from the robot configuration page.
 */
@TeleOp
public class BasicTeleOp extends BunyipsOpMode {
    private final Robot config = new Robot();

    // All subsystems must be instantiated during onInit(), otherwise the HardwareMap will be null and the robot will not be happy with you as hardware references are not loaded yet
    private SimpleMecanumDrive drive;
    private HoldableActuator arm;
    private DualServos claws;

    @Override
    protected void onInit() {
        // Required to be called to assign your hardware from your config. This will run onRuntime().
        config.init();

        // For this example, we are continuing to use the SimpleMecanumDrive. More information about which drive subsystem to use in conjunction with using RoadRunner and BunyipsLib is in the Subsystems/RoadRunner sections of this wiki.
        // SimpleMecanumDrive simply runs the Mecanum calculations for a set of four wheels, and is useful for simple implementations.
        // Review the paradigm for robot poses/vectors in the Paradigms section, as all drive subsystems will use this
        drive = new SimpleMecanumDrive(config.front_left, config.back_left, config.back_right, config.front_right); // Wheel configuration parameters are always anti-clockwise starting from the front left motor

        // HoldableActuator is a generic motor-powered component that will hold its position with an encoder when no power is supplied
        arm = new HoldableActuator(config.arm)
                .withName("Actuator"); // All BunyipsLib subsystems expose `with` methods for customisation. Review them!
                                       // `with` methods are where you will pass in hardware for limit switches, control settings, etc...
                                       // These method calls are omitted here, but review the API docs of subsystems to see what's available

        // Generic dual servo controller subsystem. Can take in 4 extra arguments to customise open/close positions, but it is recommended
        // to configure this from a hardware standpoint with scaleRange() and direction
        claws = new DualServos(config.left_claw, config.right_claw);
    }

    @Override
    protected void activeLoop() {
        // Convenience method here will make a new Robot Coordinate System vector based on the Cartesian inputs of the gamepad.
        // This will rotate it 90 degrees to match up, and negate the y component as gamepad y-input is always inverted for whatever reason.
        // Note BunyipsLib provides alias for gamepad properties left_stick_x->lsx left_stick_y->lsy and right_stick_x->rsx for convenience
        drive.setPower(Controls.vel(gamepad1.lsx, gamepad1.lsy, gamepad1.rsx));

        // These methods are exposed as per the generic HoldableActuator subsystem 
        arm.setPower(-gamepad2.lsy);  // Sets the arm to be controlled with the second gamepad's left stick, reversed.
        
        // getDebounced custom method on controllers removes the need to create your own rising-edge detection with booleans
        // This method will do rising edge detection on a selected button, in this case gamepad2.x and gamepad2.b
        if (gamepad2.getDebounced(Controls.X)) {
            claws.toggle(DualServos.ServoSide.LEFT);
        } else if (gamepad2.getDebounced(Controls.B)) {
            claws.toggle(DualServos.ServoSide.RIGHT);
        }

        // Some example telemetry can be added too. All telemetry is automatically piped through FtcDashboard and uses a custom format string.
        // The Utilities section explains this in more detail.
        // Uses .big() for HTML formatting. All telemetry objects made through .add() return a HtmlItem.
        telemetry.add("Left Claw: %", claws.isOpen(DualServos.ServoSide.LEFT) ? "Open" : "Closed").big();
        telemetry.add("Right Claw: %", claws.isOpen(DualServos.ServoSide.RIGHT) ? "Open" : "Closed").big();

        // These send stateful updates to the hardware and are required when working with subsystems yourself.
        // *NO* hardware state should be modified if update is not called.
        // You can also call BunyipsSubsystem.updateAll(); to do this in one line
        drive.update();
        arm.update();
        claws.update();
    }
}
```

## Command-based TeleOp
Subsystems are able to operate based on the BunyipsLib Task system. It is wise to familiarise yourself with the paradigm before using it, as it is powerful but needs you to think differently about robot operation. You have already used subsystems in the previous example, but the command-based implementation expands this to the complete paradigm as explained in the [Paradigms](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Paradigms) section.

>[!TIP]
>The Task paradigm is strongly recommended to use as it allows you to perform complex driver automation with ease! Tasks are also doubly used in the operation of Autonomous OpModes. While simple OpModes are easier to model against an iterative paradigm, more complex OpModes and ones with default behaviours benefit from a command-based paradigm.

Below is a TeleOp implementing the same functionality as the iterative TeleOp. Note that we extend `CommandBasedBunyipsOpMode`, and update cycles are managed by an external `Scheduler`. The intrinsics of these paradigms and OpMode variants are explained separately in the [Scheduling](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Scheduling) section.

Using the hardware-only RobotConfig example:
```java
import au.edu.sa.mbhs.studentrobotics.bunyipslib.CommandBasedBunyipsOpMode;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.DualServos;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.HoldableActuator;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.subsystems.drive.SimpleMecanumDrive;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.tasks.HolonomicDriveTask;
import au.edu.sa.mbhs.studentrobotics.bunyipslib.transforms.Controls;

/**
 * Basic Command-based TeleOp.
 * This is modelled after the basic robot from the robot configuration page.
 */
public class CommandBasedTeleOp extends CommandBasedBunyipsOpMode {
    private final Robot config = new Robot();

    private SimpleMecanumDrive drive;
    private HoldableActuator arm;
    private DualServos claws;

    @Override
    protected void onInitialise() {
        config.init();

        // Same instantiation of subsystems from the iterative approach
        drive = new SimpleMecanumDrive(config.front_left, config.back_left, config.back_right, config.front_right);
        arm = new HoldableActuator(config.arm);
        claws = new DualServos(config.left_claw, config.right_claw);
    }

    @Override
    protected void assignCommands() {
        // Command-based OpModes uses tasks. Most functions, unless they're explicitly tasks, have task and non-task variants,
        // allowing for use in both kinds of TeleOp. Tasks are accessed through the `tasks` field, which is available on all common subsystems.
        operator().whenPressed(Controls.X)
                .run(claws.tasks.toggleLeft());
        operator().whenPressed(Controls.B)
                .run(claws.tasks.toggleRight());

        // Defines default tasks that will run on the appropriate subsystem when no other task needs to run on this subsystem.
        arm.setDefaultTask(arm.tasks.control(() -> -gamepad2.lsy));
        drive.setDefaultTask(new HolonomicDriveTask(gamepad1, drive));
    }

    // periodic() is similar to the activeLoop(), allowing you to integrate any other constant loop code as well without being limited
    // by the abstraction of CommandBasedBunyipsOpMode.
    @Override
    protected void periodic() {
        telemetry.add("Left Claw: %", claws.isOpen(DualServos.ServoSide.LEFT) ? "Open" : "Closed").big();
        telemetry.add("Right Claw: %", claws.isOpen(DualServos.ServoSide.RIGHT) ? "Open" : "Closed").big();
    }
}
```

# Creating Autonomous
To create Autonomous OpModes, the `AutonomousBunyipsOpMode` instance is used. This provides the `Task` infrastructure (like the ones used from the Command-Based TeleOp) to execute a queue of tasks sequentially. The key methods to know how to use in `AutonomousBunyipsOpMode` are:
```java
add(Task); // adds a task to the queue
addAtIndex(Int, Task); // variant to add at a specific index (0 indexed), also supports Runnable instances
run(Runnable); // implicitly constructs a RunTask to add to the queue, supports a second parameter for task name
defer(Supplier<Task>); // implicitly constructs a DynamicTask to add to the queue
deferAtIndex(Int, Supplier<Task>); // same as addAtIndex but with defer
wait(Double, Time); // implicitly constructs a WaitTask to add to the queue
addFirst(Task); // adds the task to the very head of the queue
addLast(Task); // adds the task to the very tail of the queue
removeAtIndex(Int); // remove a task at an index
remove(Task); // remove a task instance from the queue
// other variants exist such as deferLast, etc...
```
Review the [API documentation](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib/-autonomous-bunyips-op-mode/index.html) for more method references.

## Simple tasks in Auto
## Dynamic selection
## RoadRunner full Auto
