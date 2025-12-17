# Mobile Robotics: Path Planning and Trajectory Control

#### Keywords

`Mobile Robotics`, `Path Planning`, `Obstacle Avoidance`, `Trajectory Tracking`, `Control Planning`, `Artificial Potential Fields`, `Linear Control`, `Nonlinear Control`, `Input-Output Linearization`, `MATLAB`.

This project addresses the **planning and control of a mobile robot in a structured environment with static obstacles**. The objective is to design a complete navigation pipeline that combines **path planning techniques** with **trajectory tracking control laws**, ensuring safe obstacle avoidance and convergence to a target configuration.

The environment is modeled through obstacle approximation and configuration space enlargement, allowing the robot to be treated as a point mass. Several **path planning strategies** are implemented and compared, while the resulting paths are executed using different **control techniques** for a unicycle-like robot model.

This project was developed as part of the coursework exam for the *Mobile Robotics* module of the *Robotics* course during the academic year **2021/2022**. 

---

### Key Features

* **Obstacle Management**: Configuration-space representation through obstacle enlargement
* **Path Planning**: Automatic generation of collision-free paths from start to goal
* **Trajectory Tracking**: Control laws to follow planned paths accurately
* **Multiple Control Strategies**: Linear, nonlinear, and input-output linearization control
* **MATLAB Simulation**: Numerical integration and graphical analysis of robot motion and errors

---

### Project Structure

* **robot.m**
  Defines the **kinematic model of the mobile robot**, including position and orientation states, and initializes simulation parameters

* **rect.m**
  Handles **environment and obstacle representation**, including rectangular obstacle definition and collision checking within the workspace

* **cont.m**
  Main **control and simulation script**.
  Integrates path planning with control planning, manages inputs, and orchestrates trajectory execution

* **control_lin.m**
  Implements **trajectory tracking using linearized control laws**, based on local error approximation in the robot reference frame

* **control_NL.m**
  Implements **nonlinear trajectory tracking control**, ensuring stronger convergence properties under persistent excitation conditions

* **control_IO.m**
  Implements **input-output (feedback) linearization control**, using a virtual control point to linearize the output dynamics

---

### Path Planning and Control

* Generation of collision-free paths using artificial potential fields and graph-based methods.
* Tracking of admissible trajectories using different control strategies.
* Comparison between planned paths and executed trajectories.
* Analysis of convergence behavior through position and error plots (`e_x`, `e_y`).

---

### Report

* **Technical Report (Italian)**:

  * Description of obstacle modeling and configuration space.
  * Detailed explanation of path planning algorithms.
  * Formal derivation and implementation of control laws.
  * Comparative analysis between path planning and trajectory tracking results.
