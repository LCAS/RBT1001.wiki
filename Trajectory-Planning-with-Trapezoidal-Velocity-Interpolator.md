# Task 1 - Implement a Trapezoidal Velocity Interpolator trajectory

In this task, you will implement a trajectory planning algorithm between a series of cartesian points such that each trajectories between points follow a three-segment path of acceleration, constant velocity, and deceleration. This leads to a trapezoidal velocity profile, and a “linear segment with parabolic blend” (LSPB) position profile, as shown in the lecture:
![lspb](https://github.com/user-attachments/assets/8dc9bedc-e4b4-4454-9b5a-481ed1385b30)


1. :arrow_forward: :technologist: Open the script `week9/trapezoidal_trajectory.py` and go to the function `plan_cartesian_trajectory(self)` which contains a template for solving the task.
2. :arrow_forward: :mag_right: explore how the function is already implemented. It defines the cartesian points `waypoint`, a maximum velocity `pdmax` and the time for completing each segment of the trajectory `time`.  It then calls the function `generate_trapezoidal_segment` for each dimension (X, Y and Z) and each pair of points in order to generate the wanted trajectories. Finally, it plots all the generated position and velocity profiles.

2. :arrow_forward: :technologist: Go to the function `generate_trapezoidal_segment` and complete the missing parts of the code (`## TODO`). 