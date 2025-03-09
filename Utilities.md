BunyipsLib has many utilities to accelerate the developer experience. This article is dedicated to some of the most common utilities in place.

>[!NOTE]
>This list of utilities is not exhaustive! There are many more utilities available throughout BunyipsLib that can be best found by searching the codebase or [API documentation](https://murray-bridge-bunyips.github.io/BunyipsLib/).

# Unit system
>The BunyipsLib unit system is modelled after the [WPILib Java Units Library](https://docs.wpilib.org/en/stable/docs/software/basic-programming/java-units.html) (*prior to* the 2025 [rewrite](https://github.com/wpilibsuite/allwpilib/pull/6958))

The units system is a tool that helps programmers avoid mistakes related to units of measurement. It does this by keeping track of the units of measurement, and by ensuring that all operations are performed with the correct units. This can help to prevent errors that can lead to incorrect results, such as adding a distance in inches to a distance in meters.

An added benefit is readability and maintainability, which also reduces bugs. By making the units of measurement explicit in your code, it becomes easier to read and understand what your code is doing. This can also help to make your code more maintainable, as it is easier to identify and fix errors related to units of measurement.

The units system has a number of features:
- A set of predefined units, such as meters, degrees, and seconds.
- The ability to convert between different units.
- Support for performing arithmetic and comparisons on quantities with units.
- Support for displaying quantities with units in a human-readable format.

>[!NOTE]
>BunyipsLib uses the unit system in various places! It is important to familiarise yourself with the inner workings of the unit system, as they are used frequently when talking about real-world units and interactions.

## Terminology

### Dimension
Dimensions represent the nature of a physical quantity, such as length, time, or mass. They are independent of any specific unit system. For example, the dimension of meters is length, regardless of whether the length is expressed in meters, millimeters, or inches.
### Unit
Units are specific realizations of dimensions. They are the way of expressing physical quantities. Each dimension has a base unit, such as the meter for length, the second for time, the kilogram for mass. Derived units are formed by combining base units, such as meters per second for velocity.
### Measure
Measures are the specific magnitude of physical quantities, expressed in a particular unit. For example, 5 meters is a measure of distance.

These concepts are used within the Unit Library. For example, the measure 10 seconds has a magnitude of 10, the dimension is time, and the unit is seconds.

## Usage

The Java units system from WPILib is available in the [`au.edu.sa.mbhs.studentrobotics.bunyipslib.external.units`](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.external.units/index.html) package. The most relevant classes are:
- The various classes for predefined dimensions, such as `Distance` and `Time`
- Units, which contains a set of predefined units. Take a look a the [`Units`](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.external.units/-units/index.html) JavaDoc to browse the available units and their types
- `Measure`, which is used to tag a value with a unit.

>[!IMPORTANT]
>BunyipsLib may use the unit system in several contexts, from taking a `Measure` instance in directly (`func(Inches.of(15))`) to supplying two arguments, usually `double` and a `Unit` of some particular derived type (`func(15, Inches)`), internally composing a `Measure`. Ensure to read the corresponding documentation to know which context is appropriate.

>[!TIP]
>The static import `au.edu.sa.mbhs.studentrobotics.bunyipslib.external.units.Units.*` gives full access to all predefined units.

### Java Generics
Units of measurement can be complex expressions involving various dimension, such as distance, time, and velocity. Nested [generic type parameters](https://docs.oracle.com/javase/tutorial/java/generics/index.html) allow for the definition of units that can represent such complex expressions. Generics are used to keep the library concise, reusable, and extensible, but it tends to be verbose due to the syntax for Java generics.

For instance, consider the type `Measure<Velocity<Distance>>`. This type represents a measurement for velocity, where the velocity itself is expressed as a unit of distance per unit of time. This nested structure allows for the representation of units like meters per second or feet per minute. Similarly, the type `Measure<Per<Voltage, Velocity<Distance>>>` represents a measurement for a ratio of voltage to velocity.

It’s important to note that not all measurements require such complex nested types. For example, the type `Measure<Distance>` is sufficient for representing simple units like meters or feet. However, for more complex units, the use of nested generic type parameters is essential.

For local variables, you may choose to use Java’s `var` keyword (if your project is on JDK 10+) instead of including the full type name. For example, these are equivalent:
```java
Measure<Per<Voltage, Velocity<Distance>>> v = VoltsPerMeterPerSecond.of(8);
var v = VoltsPerMeterPerSecond.of(8);
```

### Creating `Measure`s
The Measure class is a generic type that represents a magnitude (physical quantity) with its corresponding unit. It provides a consistent and type-safe way to handle different dimensions of measurements, such as distance, angle, and velocity, but abstracts away the particular unit (e.g. meter vs. inch). To create a Measure object, you call the `Unit.of` method on the appropriate unit object. For example, to create a `Measure<Distance>` object representing a distance of 6 inches, you would write:
```java
Measure<Distance> wheelDiameter = Inches.of(6);
```
Other measures can also be created using their `Unit.of` method:
```java
Measure<Mass> armMass = Kilograms.of(1.423);
Measure<Distance> armLength = Inches.of(32.25);
Measure<Angle> minArmAngle = Degrees.of(5);
Measure<Angle> armMaxTravel = Rotations.of(0.45);
Measure<Velocity<Distance>> maxSpeed = MetersPerSecond.of(2.5);
```

### Performing Calculations
The `Measure` class also supports arithmetic operations, such as addition, subtraction, multiplication, and division. These are done by calling methods on the objects. These operations always ensure that the units are compatible before performing the calculation, and they return a new `Measure` object. For example, you can add two `Measure<Distance>` objects together, even if they have different units:
```java
Measure<Distance> distance1 = Inches.of(10);
Measure<Distance> distance2 = Meters.of(0.254);

Measure<Distance> totalDistance = distance1.plus(distance2);

Measure<Distance> halfField = FieldTiles.of(3);
Measure<Distance> fullField = halfField.times(2);
fullField.isEquivalent(Feet.of(12)); // true
```
In this code, the units system will automatically convert the measures to the same unit before adding the two distances. The resulting `totalDistance` object will be a new `Measure<Distance>` object that has a value of 0.508 meters, or 20 inches.

This example combines the wheel diameter and gear ratio to calcualate the distance per rotation of the wheel:
```java
Measure<Distance> wheelDiameter = Inches.of(3);
double gearRatio = 10.48;
Measure<Distance> distancePerRotation = wheelDiameter.times(Math.PI).divide(gearRatio);
```

>[!IMPORTANT]
>By default, arithmetic operations create new `Measure` instances for their results. Do consider the memory impact of these objects with the JVM Garbage Collector if using many, and in memory-limited situations consider reading the Mutability and Object Creation section below.

### Converting Units
Unit conversions can be done by calling `Measure.in(Unit)`, or `Measure.to(Unit)`. The Java type system will prevent units from being converted between incompatible types, such as distances to angles. The returned values will be bare `double` values without unit information - it is up to you, the programmer, to interpret them correctly! It is strongly recommended to only use unit conversions when interacting with APIs that do not support the units library.
```java
Measure<Velocity<Distance>> maxVelocity = FeetPerSecond.of(12.5);
Measure<Velocity<Velocity<Distance>>> maxAcceleration = FeetPerSecond.per(Second).of(22.9);

double maxVelM = maxVelocity.in(MetersPerSecond); // => OK! Returns 3.81
maxVelocity.in(RadiansPerSecond); // => Compile error! Velocity<Angle> cannot be converted to Unit<Velocity<Distance>>

// Application of unit converstion to SI units for a TrapezoidalProfile
TrapezoidProfile.Constraints driveConstraints = new TrapezoidProfile.Constraints(
    maxVelocity.in(MetersPerSecond),
    maxAcceleration.in(MetersPerSecondPerSecond)
);
```

### Human-readable Formatting
The `Measure` class has methods that can be used to get a human-readable representation of the measure. This feature is useful to display a measure on telemetry or in logs.
- `toScientificString()` returns a string representation of the measure in a shorthand scientific form. The symbol of the backing unit is used, rather than the full name, and the magnitude is *represented in scientific notation*. For example, `1.234e+04 V/m`
- `toShortString()` return a string representation of the measure in a shorthand form. The symbol of the backing unit is used, rather than the full name, and the magnitude is represented in a full string, not scientific notation. For example, `1234 V/m`
- `toLongString()` returns a string representation of the measure in a longhand form. The name of the backing unit is used, rather than its symbol, and the magnitude is represented in a full, like the short string. For example, `1234 Volt per Meter`

>[!TIP]
>By default, the standard `toString()` call on a `Measure` will return the **`toShortString()` definition**!

## Mutability and Object Creation
To reduce the number of object instances you create, and reduce memory usage, a special `MutableMeasure` class is available. You may want to consider using mutable objects if you are using the units library repeatedly, such as in the robot’s periodic loop.

>[!IMPORTANT]
>It is often not necessary to use the `MutableMeasure` in BunyipsLib!

`MutableMeasure` allows the internal state of the object to be updated, such as with the results of arithmetic operations, to avoid allocating new objects. Special care needs to be taken when mutating a measure because it will change the value every place that instance is referenced. If the object will be exposed as part of a public method, have that method return a regular `Measure` in its signature to prevent the caller from modifying your internal state.

Extra methods are available on MutableMeasure for updating the internal value. Note that these methods all begin with the `mut_` prefix - this is to make it obvious that these methods will be mutating the object and are potentially unsafe! For the full list of methods and API documentation, see [the MutableMeasure API documentation](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.external.units/-mutable-measure/index.html).

| Method | Functionality |
| ------ | -------- |
| `mut_plus(double, Unit)` | Increments the internal value by an amount in another unit. The internal unit will stay the same. |
| `mut_plus(Measure)` | Increments the internal value by another measurement. The internal unit will stay the same. |
| `mut_minus(double, Unit)` | Decrements the internal value by an amount in another unit. The internal unit will stay the same. |
| `mut_minus(Measure)` | Decrements the internal value by another measurement. The internal unit will stay the same. |
| `mut_times(double)` | Multiplies the internal value by a scalar. |
| `mut_divide(double)` | Divides the internal value by a scalar. |
| `mut_replace(double, Unit)` | Overrides the internal state and sets it to equal the given value and unit. |
| `mut_replace(Measure)` | Overrides the internal state to make it identical to the given measurement. |
| `mut_setMagnitude(double)` | Overrides the internal value, keeping the internal unit. Be careful when using this! |

```java
MutableMeasure<Distance> measure = MutableMeasure.zero(Feet);
measure.mut_plus(10, Inches);    // 0.8333 feet
measure.mut_plus(Inches.of(10)); // 1.6667 feet
measure.mut_minus(5, Inches);    // 1.25 feet
measure.mut_minus(Inches.of(5)); // 0.8333 feet
measure.mut_times(6);            // 0.8333 * 6 = 5 feet
measure.mut_divide(5);           // 5 / 5 = 1 foot
measure.mut_replace(6.2, Meters) // 6.2 meters - note the unit changed!
measure.mut_replace(Millimeters.of(14.2)) // 14.2mm - the unit changed again!
measure.mut_setMagnitude(72)     // 72mm
```

>[!WARNING]
>`MutableMeasure` objects can - by definition - change their values at any time! It is unsafe to keep a stateful reference to them - prefer to extract a value using the `Measure.in` method, or create a copy with `Measure.copy` that can be safely stored. For the same reason, authors who choose to use the unit system must also be careful about methods accepting the supertype `Measure`. Review mitigation strategies on the [official docs](https://docs.wpilib.org/en/stable/docs/software/basic-programming/java-units.html#mutability-and-object-creation).

## Defining New Units
There are four ways to define a new unit that isn’t already present:
- Using the `Unit.per` or `Unit.mult` methods to create a composite of two other units;
- Using the `Milli`, `Micro`, and `Kilo` helper methods;
- Using the `derive` method and customizing how the new unit relates to the base unit; and
- Subclassing `Unit` to define a new dimension.

New units can be defined as combinations of existing units using the `Unit.mult` and `Unit.per` methods.

```java
Per<Voltage, Distance> VoltsPerInch = Volts.per(Inch);
Velocity<Mass> KgPerSecond = Kilograms.per(Second);
Mult<Mass, Velocity<Velocity<Distance>> Newtons = Kilograms.mult(MetersPerSecondSquared);
```

Using `mult` and `per` will store the resulting unit. Every call will return the same object to avoid unnecessary allocations and garbage collector pressure.
```java
@Override
protected void activeLoop() {
    // Feet.per(Millisecond) creates a new unit on the first loop,
    // which will be reused on every successive loop
    telemetry.addData("Speed", drivebase.getSpeed().in(Feet.per(Millisecond)));
}
```

>[!NOTE]
>Calling `Unit.per(Time)` will return a `Velocity` unit, which is different from and incompatible with a `Per` unit!

New dimensions can also be created by subclassing `Unit` and implementing the two constructors. Note that `Unit` is also a parameterized generic type, where the generic type argument is self-referential; `Distance` is a `Unit<Distance>`. This is what allows us to have stronger guarantees in the type system to prevent conversions between unrelated dimensions.

```java
public class ElectricCharge extends Unit<ElectricCharge> {
    public ElectricCharge(double baseUnitEquivalent, String name, String symbol) {
        super(ElectricCharge.class, baseUnitEquivalent, name, symbol);
    }

    // required for derivation with Milli, Kilo, etc.
    public ElectricCharge(UnaryFunction toBaseConverter, UnaryFunction fromBaseConverter, String name, String symbol) {
        super(ElectricCharge.class, toBaseConverter, fromBaseConverter, name, symbol);
    }
}

public static final ElectricCharge Coulomb = new ElectricCharge(1, "Coulomb", "C");
public static final ElectricCharge ElectronCharge = new ElectricCharge(1.60217646e-19, "Electron Charge", "e");
public static final ElectricCharge AmpHour = new ElectricCharge(3600, "Amp Hour", "Ah");
public static final ElectricCharge MilliampHour = Milli(AmpHour);
```

# Classpath scanning
BunyipsLib with the assistance of Dairy Sinister can perform classpath scanning. Classpath scanning allows programs at runtime to know what classes are present in the APK, and through reflection, classes at runtime can modify and hook into behaviours.

You likely won't interact directly with the classpath scanning utilities, which include functions such as the `Scanner` and `@Preload `/`@Pinned` annotations. These delve into more advanced topics available as part of Sinister's runtime, [Sloth](https://github.com/Dairy-Foundation/Sloth), which is not covered in this wiki. Most needs for classpath scanning are readily implemented via the `@Hook`, or at most by using Sloth's `AppHookScanner`.

## Static OpMode getter
The `BunyipsLib` class provides access to the OpMode via a singleton pattern, `BunyipsLib.getOpMode()`, which can be used to access the currently running `OpMode` from anywhere. This plays hand-in-hand with the `BunyipsOpMode.getInstance()` method, which is a static accessor to the currently running `BunyipsOpMode`.

## The `@Hook`
Leveraging the classpath scanning capabilities of BunyipsLib, the `@Hook` is an annotation affixed to any static method that
causes it to execute pre-initialisation, pre-start, or post-stop for **any** running OpMode.

An OpMode with a `@Hook` does not have to be a `BunyipsOpMode` in order to run. Hooks apply to all OpModes, including Blocks.

The `@Hook` can also be implemented in user-space. A method eligible to be a hook must be static, take no arguments, and be annotated with `@Hook` with an `on` target of `PRE_INIT`, `PRE_START` or `POST_STOP`.
```java
// context of any class built to the robot visible to the classpath scanning operation

@Hook(on = Hook.Target.PRE_INIT, priority = 0) // higher priorities are run before lower priorities, default priority is 0
private static void preInit() {
    // ...
}
```

This block of code will execute on the pre-initialisation of any OpMode, with the current OpMode available through `BunyipsLib.getOpMode()`.

Some already used applications of the `@Hook` allow BunyipsLib to run static cleanup, initialise early, and provide RobotConfig auto-initialisation regardless of running OpMode.

For further information, review the corresponding API documentation.

# `UserSelection`
The `UserSelection` class is an asynchronous task that queries the user for an input and returns the result in the form of a `Future<T>` or callback.

It is not linked to the BunyipsLib `Task` system.

>[!WARNING]
>`UserSelection` is one of the rare classes in modern BunyipsLib that still depends on `BunyipsOpMode`. Using `UserSelection` outside of a `BunyipsOpMode` context is currently impossible and will raise an exception.

AutonomousBunyipsOpMode internally composes a `UserSelection` to provide the `onReady` method, which returns the result of the `UserSelection` as a `RefCell<?>`.

## Usage
Review the [Creating OpModes](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Creating-OpModes) section for `UserSelection` use in AutonomousBunyipsOpMode.

For general use, construct a new `UserSelection` with generic type parameter T.
```java
// This example will use Strings
UserSelection<String> selection = new UserSelection<>(this::callback, "option 1", "option 2" /* varargs */);

private void callback(@Nullable String cb) {
    // do something with cb string, which can either be "option 1" or "option 2" or null
}
```

This selection can then be run on a thread using the `Threads` utility, or you can manually call `.call()` to run it while blocking. Review the `Threads` source file for more information on the `Threads` utility.

A `UserSelection` can only run in BunyipsOpMode `dynamic_init`, and if the selection ends early, both the callback and result from `.call()` will be null. While a selection is active, telemetry will be utilised with flashing bars and instructions on selecting a selection via either `gamepad1` or `gamepad2`.

>[!TIP]
>The most used class for `UserSelection` (and thereby `setOpModes`) implementations is the [`StartingConfiguration`](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.transforms/-starting-configuration/index.html).

## Chaining selection
Chaining user selections is an advanced feature of `UserSelection`, allowing you to make "menus" which can provide permutations to an OpMode. Instead of simply selecting one item of type `T`, this feature uses type erasure to allow you to pick multiple options, which `UserSelection` will pick up and automatically parse for the user.

To use chaining, simply pass in an array (`T[]`) or collection (`Collection<T>`) as your type parameter `T` (vararg of arrays), which will represent each element of the array as its own layer.

For instance, suppose:
```java
new UserSelection(this::callback, Arrays.asList("a", "b", "c"), Arrays.asList(1, 2, 3));
```
type `T` here would be of `Collection<Object>`, which applies to any array due to type erasure.

`UserSelection` will parse these arrays as their own layers, and then sequentially display each layer (e.g. first asking "a", "b", "c", then after asking between 1, 2, 3) to the user so they can make a selection for each layer. Arrays do not have to be of the same size.

### Interpreting the result
Since `T` is now of `Collection<Object>` (or `Object[]`), the results are inserted back into an array and sent to the callback and `.call()` result.

If you were to use the previous example, and selected the 1st and 3rd objects, you would get back a `Collection<Object>` which contains `["a", 3]`. This type erasure of taking in `T[][]` allows us to return one singular array back, filled with the results from each layer.

>[!IMPORTANT]
>If `UserSelection` is ended midway while chaining (such as PLAY being pressed before the layers are completed), the array will be returned back, but filled to the length of layers with null.
>
>For instance, if the previous example ends after the user only selects the first layer, `["a", null]` is returned.
>
>Do note that if the user does not interact with *any* layer, and presses PLAY without selecting anything, the entire `T` object will be null.

>[!NOTE]
>If you'd like to disable chaining, simply call `disableChaining()` on the `UserSelection`/`setOpModes` object.

## Caption layers
`UserSelection` also supports captioning what the header text will say when the selection process is running. By default, all layers read `SELECT AN OPTION`, but can be customised for each layer.

>[!IMPORTANT]
>If you're not using chaining selections, this will be equivalent to editing caption layer 0.

To edit a layer caption, changing the header text for the selection, use the builder-like pattern:
```java
new UserSelection(this::callback, Arrays.asList("a", "b", "c"), Arrays.asList(1, 2, 3))
    .captionLayer(0, "PICK A LETTER")
    .captionLayer(1, "PICK A NUMBER");

// also works on setOpModes(...).captionLayer(...);
// e.g.
setOpModes(10, 20, 30, 40).captionLayer(0, "PICK DISTANCE");
```

For more information, review the API docs of `UserSelection` ([here](https://murray-bridge-bunyips.github.io/BunyipsLib/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib/-user-selection/index.html)).

# HTML and `Text`
The `DualTelemetry` object used natively in the `BunyipsOpMode` uses HTML formatting to provide colours, text size, and styling to telemetry messages.

BunyipsLib also uses a custom format string solution rather than the general `String.format` method, which is **essential** to know for the various places format strings are natively implemented.

## BunyipsLib Format String

`String.format` requires the use of format specifiers, similar to C. The format string used in BunyipsLib expands upon this concept, but instead uses a singular `%` to specify where values should be substituted.

>[!NOTE]
>The format string used in BunyipsLib is very similar to the built-in `MessageFormat`. It only requires one placeholder value, and internally calls `toString()` on given parameters.

```java
String a = Text.format("This is my % string, %, %, %", "cool", 1, 1.2, new Object());
a; // This is my cool string, 1, 1.2, java.lang.Object@XXXXXXXX
```

>[!TIP]
>If you want to actually include a percentage symbol (%) in your string, append two `\\` before it (e.g. `Text.format("%\\%", 100); // 100%`)

Internal methods that support a variable argument of extra parameters, such as in telemetry, logging, etc. all use this specification.

>[!NOTE]
>If you wish to do any formatting as you normally would through a `String.format` call, you can consider the `Mathf.round` function for trimming long floating point values, or use a conventional `String.format`.

>[!TIP]
>`Text` offers a `StringBuilder`-like class, through `Text.builder()`, which internally composes `Text.format` calls on the `append` method (e.g. `Text.builder().append("hello %", "world").build()` -> `hello world`). It is used internally. 

## HTML
You can construct telemetry-friendly styling using the [`Text.html()` builder](https://bunyipslib.api.bubner.me/-bunyips-lib/au.edu.sa.mbhs.studentrobotics.bunyipslib.util/-text/-html-builder/index.html) (which is effectively a `StringBuilder` but styling is mentioned instead of the usual `append`), or you can consult this table to see what common options are available for you, and you can make the HTML tags yourself:

| Function | Opening Tag | 
| -------- | ------- |
| Bold     |  \<b>   |
| Italic   |  \<i>   |
| Big      | \<big>  |
| Small    | \<small>|
| Underline| \<u>    |
| Strikethrough | \<s> |
| Superscript | \<sup> |
| Subscript | \<sub> |
| Header (1-6) | \<hX>, X from 1-6 |
| Monospace | \<font face="monospace"> |
| Foreground Color | \<font color="CSS_COLOUR"> |
| Background Color | \<span style="background-color:CSS_COLOUR"> |

>[!TIP]
>If you're using a `DualTelemetry` instance, such as the `telemetry` field of `BunyipsOpMode`, adding an object to telemetry through `add()` will return an `HtmlItem`, which can be used to quickly style the entire message (e.g. `telemetry.add("hi").color("red").bold();`)

# Logcat
BunyipsLib automatically logs and reports errors into Logcat, the Android logger that the SDK also uses to log operations. To access Logcat in Android Studio, connect to the robot, and while the app is connected open the Logcat panel on the left.

BunyipsLib-related logs will always be stored under the `BELLOWER` tag by default.

To add your own logs to be shown in Logcat, use the `Dbg` class.

>[!IMPORTANT]
>All `Dbg` messages use the `Text` format string, as described in the above section.

| Method       | Log Level  | Description |
|-------------|-----------|-------------|
| **`Dbg.log()`** | INFO      | The most commonly used log call for user code. Displays logs in Logcat at an INFO level. Used mainly by user code rather than BunyipsLib internals. |
| **`Dbg.logd()`** | DEBUG     | Used mostly for BunyipsLib internal logs. Displays logs at a DEBUG level. |
| **`Dbg.logv()`** | VERBOSE   | Used for behaviors that always occur, such as notifying method execution in `BunyipsOpMode`. Logs at a VERBOSE level. |
| **`Dbg.warn()`** | WARN      | Logs warnings, prepended by `WRN_PREPEND` (default: `! `). Used for peculiar program states that should be reported to the user. |
| **`Dbg.error()`** | ERROR     | Logs errors, prepended by `ERR_PREPEND` (default: `!! `). Used when continuing execution would result in degraded functionality. |
| **`Dbg.stamp()`** | INFO      | Logs an INFO message with the current user method context. Optionally includes `BunyipsOpMode`'s `MovingAverageTimer.elapsedTime()`. Useful for sanity check logs. |
| **`Dbg.logTmp()`** *(Deprecated)* | INFO      | Functions the same as `Dbg.log()` but is deprecated for static code analysis to catch temporary log calls that shouldn't be committed. |

>[!TIP]
>All `Dbg` methods support taking in a class instance or stack trace element that will be auto-prepended to the message, such as `Dbg.log(getClass(), "error %", 1);` will show up as an INFO: `[SimpleClassName] error 1`

# Catch-all exception handler
Tying hand-in-hand with the `Dbg` class, a catch-all exception handler is implemented via the `Exceptions` class.

The exceptions handler is used internally across BunyipsLib, in places such as `BunyipsOpMode` and derivatives, `Task`, `BunyipsSubsystem`, and in any general place where user-code is exposed.

If an exception is caught with this handler, it is swallowed and logged to Logcat via `Dbg.error()` (and `Dbg.sendStackTrace()`, an implementation of `error`), and also logged to an error-out. This error-out for BunyipsLib implementations is the Driver Station telemetry log, which will show up at the very bottom of your telemetry.

>[!IMPORTANT]
>`Exceptions` will **NOT** catch `InterruptedException`, `ForceStopException`, `Error` instances, or the `Exceptions.EmergencyStop`. If you want to terminate an OpMode immediately, you can throw a new `Exceptions.EmergencyStop` which `Exceptions` will not swallow.

There is no setup you need to do to use the catch-all handler using all BunyipsLib utilities. If you'd like to use it manually for finer-grain exception control, you can use one of two ways:
```java
try {
    someRiskyCode();
} catch (Exception e) {
    Exceptions.handle(e, DualTelemetry::smartLog); // Logs to dashboard and to the DS
}

// More concisely, you can pass single functions as a reference, which will perform the above code the same,
// and auto-report to DualTelemetry.smartLog
Exceptions.runUserMethod(this::someRiskyCode);
```

# Memory
Oftentimes, storing data in your OpModes is necessary for operation. However, storing information across different OpModes does need some consideration. Fortunately, there exists a utility class, `Storage`, which handles both in-memory (from robot power on), and long-term storage (saved to disk).

>[!TIP]
>Like volatile storage, motor encoders do not reset between OpModes, so the position calls on them will persist until the next power cycle!

There exists a few integrated fields for volatile memory storage, including last known odometry position, last known alliance from a `StartingConfiguration` selection via `UserSelection`, a list of all hardware device errors from a `RobotConfig`, and a general in-memory `HashMap` for you to use. These can be accessed via the `Storage.memory()` singleton.
```java
Storage.memory().lastKnownPosition; // auto-updated via the Accumulator
Storage.memory().lastKnownAlliance; // auto-updated via a StartingConfiguration selection on UserSelection
Storage.memory().setVolatile("key", "value");
Storage.memory().getVolatile("key"); // returns "value" as an Object
```

For long term storage, a GSON-serialised object is saved to disk in the robot data directory, under a file called `bunyipslib_storage.json`.
It can be used to store any seralisable Java object. A try-with-resources (or a try-finally with a `close()` invocation) should be used to access, modify, and remove values, through the `Storage.filesystem()` singleton.
```java
try (Storage.Filesystem fs = Storage.filesystem()) { // try-with-resources
    fs.access().put("object", new Object()); // saved to disk after the block
    fs.access().get("object");
}
```

For static implementations across BunyipsLib, the primary cleanup method `Storage.resetAllStaticFieldsForOpMode()` is in this class. It is useful if you are using your own OpMode abstractions.

# Filters
BunyipsLib offers several filters for fusing and evaluating data. These are integrated as static classes of the overarching `Filter` class.
## Weighted Fusion
The `Filter.WeightedFusion` takes two sensor inputs and evaluates their average as per a singular gain. This gain handles how much "weight" is distributed between them, such that having a gain set with `[0.5, 0.5]` trusts both sensors equally, and `[1.0, 0.0]` trusts the first sensor with full certainty.
```java
DoubleSupplier input1 = () -> 0;
DoubleSupplier input2 = () -> 1;
Filter.WeightedFusion filter = new Filter.WeightedFusion(new DoubleSupplier[]{input1, input2}, new double[]{0.5, 0.5});
filter.getAsDouble(); // returns 0.5
```

## Low Pass Filter
The [low-pass filter](https://en.wikipedia.org/wiki/Low-pass_filter) is used for smoothening out data over time. It may introduce phase lag, however, it is useful in applications such as noisy derivative data - internally used in the `Encoder` and `PIDFController`.

A singular gain controls the filter, which is bounded in the domain (0, 1) exclusive. Higher gains towards 1 will smooth and take longer to respond to changes in the source data, whereas lower values towards 0 will react faster but be subject to more noise.
<div align="center">
<img src="https://github.com/user-attachments/assets/8a7f5166-322f-4bfe-bd7e-27abd155ffa9" width="50%" />
</div>
<br>

```java
Filter.LowPass filter = new Filter.LowPass(0.8);
filter.apply(processVariable); // processVariable is a double
```
## 1D Kalman Filter
The [Kalman filter](https://en.wikipedia.org/wiki/Kalman_filter) is smarter version of a filter that allows sensor data to be fused by maintaining estimates and state transitions of a particular system.

It consists of two gains, being R, which puts more trust in the model of the system, such a kinematic model that reflects a perfect universe, and Q, which is the sensor reading trust. A well-balanced filter is able to smooth out data and reject disturbance while not introducing any phase lag.

<div align="center">
<img src="https://github.com/user-attachments/assets/fda7a908-3b35-497b-af62-1c4e89be7c3e" width="50%" />
</div>
<br>

The Kalman filter in BunyipsLib is only implemented for 1-dimension. You can read more about the Kalman filter implemented [here](https://www.ctrlaltftc.com/advanced/the-kalman-filter).

```java
Filter.Kalman filter = new Filter.Kalman(0.4, 0.3); // 0.4 is R gain, 0.3 is Q gain
filter.calculate(absoluteModel, sensorReading);
// or filter.calculateFromDelta(modelIncrement, sensorReading);
```

# BunyipsLib-optimised external programs
Several modified external programs exist that accompany BunyipsLib to accelerate development. These programs are forked to be compatible with BunyipsLib syntax and paradigms natively, described below in order of usefulness.

>[!IMPORTANT]
>Many additional external tools that are not mentioned here exist that can improve the developer experience. These include programs such as EOCV-Sim/PaperVision for vision, XML configuration generators, and other useful programs.
>
>It may be the case that any provided code (for example, exports from EOCV-Sim) needs modification to conform to the BunyipsLib API (such as using a `Processor` with a data-type that provides contour/etc. data), which is something you should know how to do when using other programs.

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