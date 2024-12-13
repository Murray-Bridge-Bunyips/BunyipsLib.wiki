BunyipsLib exposes three primary OpMode-related paradigms that can be used to construct a functional OpMode.

# Iterative TeleOp
The simplest and most naive implementation is the iterative TeleOp. Commands are sent in a procedural manner according to an active loop, and update calls execute the new state on the actual hardware. This execution cycle is shown below, and is very simple.
<div align="center">
<img src="https://github.com/user-attachments/assets/972d975e-02ba-4923-95bb-6a809dce2cf8" width="60%" />
</div>
<br>

It is made with guarantee that without a call to `update()`, no hardware changes will propagate.

# Commanded TeleOp
# Autonomous