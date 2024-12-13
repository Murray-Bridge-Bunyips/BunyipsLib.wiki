BunyipsLib exposes three primary OpMode-related paradigms that can be used to construct a functional OpMode.

# Iterative
The simplest and most naive implementation is the iterative paradigm. Commands are sent in a procedural manner according to an active loop, and update calls execute the new state on the actual hardware. This execution cycle is shown below, and is very simple. The iterative implementation of subsystem event loops is the default throughout BunyipsLib (present in general use of subsystems and via `BunyipsOpMode`).
<div align="center">
<img src="https://github.com/user-attachments/assets/972d975e-02ba-4923-95bb-6a809dce2cf8" width="60%" />
</div>
<br>

It is made with guarantee that without a call to `update()`, no hardware changes will propagate.

# Commanded
The command-based OpMode is an extension of the iterative paradigm. A scheduler automatically handles the update cycle, and commanding methods are handled by triggering events. The commanded implementation is offered through the `Scheduler` class, alternatively built-in if you use the `CommandBasedBunyipsOpMode`.
<div align="center">
<img src="https://github.com/user-attachments/assets/2931033a-c006-40e2-9d16-224a8247f354" width="60%" />
</div>
<br>

Bindings are defined once per OpMode, along with tasks to accomplish when these bindings are met. These tasks are executed by the `Scheduler` on the desired subsystem, and the `update()` call is handled internally.

# Autonomous
Autonomous operations are a subset of the command-based paradigm. A queue of tasks is scheduled in initialisation, then executed one by one until the queue is completed. This is similar to a commanded binding of a singular `SequentialTaskGroup`, set to run instantly when the OpMode begins. The queued autonomous paradigm is available in the `AutonomousBunyipsOpMode` OpMode.
<div align="center">
<img src="https://github.com/user-attachments/assets/97852d80-5963-4422-a06b-04e95135c281" width="60%" />
</div>
