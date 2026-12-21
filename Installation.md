>[!NOTE]
>[BunyipsFTC](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC) users (members of the MBHS Student Robotics Club), BunyipsLib is already installed into the BunyipsFTC repo. All you need to do is create a new Gradle configuration for your robot by following the steps on the [rookie guide](https://bunyipslib-for-rookies.wiki.bubner.me/3/new-robot.html) or alternatively [here](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC/blob/63c052b95a4ebb2d6af2bf7e1e4e0ff03da7484e/TeamCode/Common/src/main/java/org/firstinspires/ftc/teamcode/common/README.md#making-a-new-robot). Other repositories should follow the installation instructions.

BunyipsLib is distributed via a `git submodule`. This allows for direct source code modification by
you, as BunyipsLib should work harmoniously with your codebase.

To get BunyipsLib in your codebase, you'll need experience with `git`, the Gradle build system, and
the command line (used in this tutorial). The recommended FTC SDK version is specified with one of the badges at the top
of the [README](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/blob/master/README.md). The specified version is the one that BunyipsLib is
tested with and will have the most compatibility. Generally, this is the latest version of the SDK as offered by FTC.

>[!IMPORTANT]
>BunyipsLib is developed and tested using Java 17. You may need to change your Gradle JDK to match if you get compilation errors.

### Integrating BunyipsLib into your codebase

1. **Getting the code**  
   From the top-level directory in your own FtcRobotController fork,
   run `git submodule add https://github.com/Murray-Bridge-Bunyips/BunyipsLib`, which should clone
   and create a new BunyipsLib folder with the source code.<br><br>
2. **Adding dependencies**  
   BunyipsLib depends on RoadRunner, FtcDashboard, Dairy Sloth, and Kotlin. These tools make development faster and are legal FTC tools.  
   You will first need to install *Kotlin v2.3.21*, alongside Dokka which is used for generating documentation.
   To do this, go to your copy of the FtcRobotController project, and open the top-level `build.gradle` file. Copy in the lines that are modified in the snippet below between the `buildscript` braces. Append these properties to their appropriate area.
```gradle
buildscript {
   ext.kotlin_version = '2.3.21'
   ext.dokka_version = '2.3.1'

   dependencies {
       classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
       classpath "org.jetbrains.dokka:dokka-gradle-plugin:$dokka_version"
   }
}
```
Your top-level `build.gradle` should look something like [this](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC/blob/1873edd198e138ae4e24055440ddff4ec96c9b12/build.gradle). Note that this will install Kotlin on a global scope, meaning you can use Kotlin in user code too with the above dependency setup.

You will also need to add `apply plugin: 'kotlin-android'` to your TeamCode `build.gradle` file. Additional information on Kotlin installs for FTC projects can be found [here](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/installing_kotlin/Installing-Kotlin.html).

>[!IMPORTANT]
>These installation instructions are for BunyipsLib v9.x.x. Older versions contain different dependencies which are noted below.

After you've done this, go to your `build.dependencies.gradle` file located in your top-level
directory and paste the following dependencies in the `dependencies {}` block:

```gradle
implementation "dev.frozenmilk.sinister:Sloth:0.3.2"
implementation "com.acmerobotics.roadrunner:core:1.0.1"
implementation "com.acmerobotics.slothboard:dashboard:0.3.2+0.6.0"
implementation("com.acmerobotics.roadrunner:ftc:0.1.25") {
    exclude group: "com.acmerobotics.dashboard"
}
```

Finally, add these to the top `repositories {}` block in the same file:

```gradle
maven { url = 'https://maven.brott.dev/' }
maven { url = 'https://repo.dairy.foundation/releases' }
```

Your dependencies file should look something
like [this.](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC/blob/1873edd198e138ae4e24055440ddff4ec96c9b12/build.dependencies.gradle)

>[!NOTE]
>For BunyipsLib <5.0.0 - ≥5.1.0 note that PhotonFTC is a dependency, so the annotation can be removed from `BunyipsOpMode` if you don't wish to use it. (Photon is now optionally defined at your user-level OpModes, due to severe bugs and since the project is [now archived](https://github.com/Eeshwar-Krishnan/PhotonFTC). The last stable version of Photon is version v3.0.1-ALPHA).

>[!NOTE]
>For pre-BunyipsLib v7.0.0, the `build.dependencies.gradle` file uses different dependencies. You can find the correct dependencies [here.](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC/blob/7c903e48af2adab1dee11a02bfe0c84408bdff71/build.dependencies.gradle)

5. **Telling Gradle BunyipsLib exists**  
   First, we need tell Gradle to build BunyipsLib as well. To do this, open `settings.gradle` in
   your top-level directory and append the following lines.

```
include ':BunyipsLib'
include ':BunyipsLib:MeepMeep'
```

Finally, we need to tell Gradle that we want to integrate BunyipsLib with the TeamCode module. Open
the `build.gradle` file associated with the TeamCode module, and append to the `dependencies {}`
block:

```
implementation project(':BunyipsLib')
```

5. **Gradle sync**  
   In Android Studio, run a Gradle Sync (Ctrl+Shift+O) to ensure your classpaths are updated with
   BunyipsLib and your dependencies are downloaded. Run a build of the project and resolve any Gradle JDK issues (use JDK 17).<br><br>
6. **You're done!**  
   You now have access to BunyipsLib. Ensure to read how to update BunyipsLib and how to ensure your
   future cloners can get BunyipsLib in their local repositories.

### Using the BunyipsLib submodule in a clone of your fork

For new cloners of your fork with BunyipsLib, you can simply
run `git clone --recurse-submodules <YOUR_REPO>`.  <br><br>
For repositories that already exist, run `git submodule update --init --recursive`, to fetch the
submodule that was placed in your `.gitmodules` top-level directory file.

### Updating BunyipsLib

BunyipsLib is continually getting updates to ensure the latest features have been rigorously
debugged and tested. To ensure that you *aren't* using code that I've accidentally implemented a
30-gigabyte memory leak into (it has happened before), you'll need to know how to update it.

Navigate to the directory of your BunyipsLib submodule, and run `git pull` on the `master`
branch for the latest dev changes. This should bring any changes into your repository. If you wish to use a more
stable version of BunyipsLib, you can switch to the SemVer tags that are available in the repository
using `git checkout <tag>`
and available in the [Releases](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/releases/) section. These versions
are more
stable and are less likely to have runtime errors or bugs, with changes fully documented.

Patch notes are created for each version describing changes that need to be made in codebases since the last latest version.
Dependency versions may also update. When this happens, update your dependency versions to the new ones listed on this page.

FTC SDK updates must be orchestrated manually usually with Git merging. BunyipsLib does not handle this.

>[!WARNING]
>Your main TeamCode package should be `org.firstinspires.ftc.teamcode`, in order to ensure compatibility with the class loader and additional SDK features such as the Java to Blocks (myBlocks) interfaces. Standard FtcRobotController forks do not need to worry about this.

# Using Sloth Load (Fast SDK deployment)
BunyipsLib comes integrated with Dairy [Sloth](https://github.com/Dairy-Foundation/Sloth), a runtime for Dairy Sinister 2.0. Many features of Sinister are used internally by BunyipsLib, but Sloth allows dynamic loading of the SDK modules to assist in build times.

Many programmers know the struggle of waiting for Gradle to execute, and one of the primary benefits of Sloth is that this installation time is now cut down to **around 2 seconds** for a full deployment. Sloth also supports keeping changes across power cycles.

>[!IMPORTANT]
>For maximum reliability, a full standard build should be performed to eliminate any risk of unexpected bugs in the hot-reloading module. A general tip is to do this at the end of your debugging session with the robot, or before it goes into competition.

Using Sloth Load in BunyipsLib simply requires you to add the Load Plugin and Gradle configuration. For standard SDK projects, use the installation instructions [here](https://github.com/Dairy-Foundation/Sloth#load-plugin).

For projects such as the MBHS Student Robotics Club [BunyipsFTC](https://github.com/Murray-Bridge-Bunyips/BunyipsFTC), you can follow this quick list, or follow the [official instructions here](https://github.com/Dairy-Foundation/Sloth#load-plugin):
1. Add this segment to your robot module's `build.gradle`
```groovy
buildscript {
    repositories {
        mavenCentral()
        google()
        maven { url "https://repo.dairy.foundation/releases" }
    }
    dependencies { classpath "dev.frozenmilk:Load:0.3.2" }
}
apply plugin: "dev.frozenmilk.sinister.sloth.load"
```
>[!NOTE]
>The Sloth Load version updates with the version of Sloth as defined in your project.
2. Gradle sync and perform a standard build to your robot
3. Add a new build configuration in the top menu with the robot selector
4. Select Gradle, give it a name (such as `Robot (Sloth Load)`, Robot being your module name such as `Proto`, `Vance`, `Joker`, etc.)
5. Set the run target to `:Robot:deploySloth` (use your module name instead of Robot)
6. Save this new configuration, note you can save this configuration as a project file in the top right for it to sync on GitHub for others (recommended)
7. Apply and select your standard build configuration (`Android App/Robot`, etc.)
8. Under Before launch at the bottom, click the plus and add a Run Gradle task
9. In the Gradle project type `:Robot` (use your module name) and select the first suggestion
10. Set the Tasks field to `removeSlothRemote`
11. Click OK and use the up arrow to move the Run Gradle task you just made above `Gradle-aware Make`
12. You're done. You can deploy via Sloth Load by running this Gradle task you just made, but ensure to perform a full build before using Sloth Load. If something goes wrong, try another full build install as some files may not have made their way to the robot.

>[!NOTE]
>Sloth Load will hot-reload any changes made inside your robot module. It will not fast-reload any changes you make to BunyipsLib; a conventional install will be required. Changing BunyipsLib code and performing a fast-reload with dependencies on changed code will result in undefined/crashing behaviour.

>[!IMPORTANT]
>Sloth is very recent software. It may have unexpected crashes or undefined behaviour. Always run a full build when in doubt.

# What's next?
Once you've installed BunyipsLib, start looking at the various [paradigms](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Paradigms) related to using BunyipsLib, as well as how to [configure your robot](https://github.com/Murray-Bridge-Bunyips/BunyipsLib/wiki/Robot-Configuration).