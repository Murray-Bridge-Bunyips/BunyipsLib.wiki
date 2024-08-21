# Robot Configuration and Setup

Once you've installed BunyipsLib onto your codebase, you will need to create a config file for your robot. This file serves as a way for your code to find all your physical components, like motors, servos, cameras, etc. Below is an example of a basic config file.

>[!IMPORTANT]
>Don't forget to properly configure a Robot Configuration with the Driver Station. The config file for your robot here should effectively mirror the saved configuration. More info [here](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/index.html).

```java
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorEx;
import com.qualcomm.robotcore.hardware.DcMotorSimple;
import com.qualcomm.robotcore.hardware.Servo;

import org.firstinspires.ftc.robotcore.external.hardware.camera.WebcamName;
import org.murraybridgebunyips.bunyipslib.RobotConfig;

/**
 * An example config, with recommended documentation practices.
 *
 * @author Your Name Here, YYYY
 */
public class ExampleConfig extends RobotConfig {
    /**
     * USB: Webcam "webcam"
     */
    public WebcamName webcam;

    /**
     * Control 0: front_left
     * This is the port it's plugged into and the name of the motor it's saved under in the driver hub.
     * The variable name and the name saved in the driver hub can be different.
     */
    public DcMotorEx front_left;

    /**
     * Control 1: front_right
     */
    public DcMotorEx front_right;

    /**
     * Control 2: back_left
     */
    public DcMotorEx back_left;

    /**
     * Control 3: back_right
     */
    public DcMotorEx back_right;

    /**
     * Expansion 0: arm
     */
    public DcMotorEx arm;

    /**
     * Control Servo 0: left_claw
     */
    public Servo left_claw;

    /**
     * Control Servo 1: right_claw
     */
    public Servo right_claw;

    @Override
    protected void onRuntime() {
        // This is where all the variables we just declared are assigned to actual physical components.

        // The string in here should be the name that the component is assigned in the driver hub.
        front_left = getHardware("front_left", DcMotorEx.class, (d) -> {
            // This is where you change settings based on your needs for each component
            // For example, this team needs their front left wheel to have a reversed direction
            // These will differ based on your team's needs and your robot's build.
            d.setDirection(DcMotorSimple.Direction.REVERSE);
        });
        front_right = getHardware("front_right", DcMotorEx.class, (d) -> {
            // These lambda functions passing `d` will only run if the hardware was found therefore no unexpected
            // NullPointerExceptions can be thrown here.
            d.setDirection(DcMotorSimple.Direction.REVERSE);
        });
        back_left = getHardware("back_left", DcMotorEx.class, (d) -> {
            d.setDirection(DcMotorSimple.Direction.REVERSE);
        });
        back_right = getHardware("back_right", DcMotorEx.class, (d) -> {
            d.setDirection(DcMotorSimple.Direction.REVERSE);
        });

        arm = getHardware("arm", DcMotorEx.class, (d) -> {
            // You should familiarise yourself with the standard operations of the DcMotor, including ZeroPowerBehaviour.
            // This can be found in the FTC docs.
            d.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
            d.setDirection(DcMotorSimple.Direction.REVERSE);
        });

        // Defining servos.
        left_claw = getHardware("left_claw", Servo.class);
        // Depending on your hardware, you may need to set the range at which the servo goes manually.
        right_claw = getHardware("right_claw", Servo.class, (d) -> d.scaleRange(0.2, 1.0));
    }
}
```
> [!WARNING]
> If you improperly configure a device, a warning will be displayed on the Driver Station at runtime. This will not crash your OpMode as it usually would (as BunyipsLib will try to handle this exception and continue execution), but it is important to configure these devices properly.

## Adding configuration for RoadRunner
> [!NOTE]
> This section is only required if you plan to use RoadRunner drive functionality such as a localizer or odometry. It is highly recommended you tune and set up RoadRunner.

When using RoadRunner with your robot, your config file will need extra content for it. The values below are examples from the Mulyawonks CENTRESTAGE Robot, Wheatley. Place them in your `onRuntime()` method.

**You will need to tune your robot to find the correct values. You can find more info in our wiki [here](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/RoadRunner) or on the RoadRunner guide [here](https://rr.brott.dev/docs/v0-5/quickstart/tuning/).**

```java
// Do not use these constants, they are simply an example and you will need to find your own
driveConstants = new DriveConstants.Builder()
                .setTicksPerRev(28)
                .setMaxRPM(6000)
                .setRunUsingEncoder(false)
                .setWheelRadius(Millimeters.of(75).divide(2))
                .setGearRatio(1.0 / 13.1)
                .setTrackWidth(Inches.of(20.5))
                // ((MAX_RPM / 60) * GEAR_RATIO * WHEEL_RADIUS * 2 * Math.PI) * 0.85
                .setMaxVel(InchesPerSecond.of(41))
                .setMaxAccel(InchesPerSecond.per(Second).of(41))
                .setMaxAngVel(DegreesPerSecond.of(175))
                .setMaxAngAccel(DegreesPerSecond.per(Second).of(175))
                .setKV(0.0145)
                .setKStatic(0.06422)
                .setKA(0.001)
                .build();

// Additional configuration for dead wheels (if using), or drivetrain weights is made here too. Ensure to assign them to public fields just like your hardware.
```