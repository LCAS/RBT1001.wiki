Let's start from the specifics of the robots, i.e. looking at the max velocity for each joint:
![Screenshot from 2024-03-06 20-52-11](https://github.com/LCAS/RBT1001/assets/7307164/59963309-33bf-4483-b378-f577a83da300)

## Equations to compute
 Here are taken from the lecture slides:

<img width="750" alt="image" src="https://github.com/LCAS/RBT1001/assets/7307164/45032c09-2305-40f4-898e-fb75e173b2a3">

## Now, you will implement a trapezoidal velocity interpolator
This will generate the position and velocity trajectories to move from point A to point B, so that the position is smooth during trajectory.

1. open the script `src/week5/scripts/trajectory.py` in the editor.
2. Implement the Trapezoidal trajectory as described in the lecture. The code takes in input the initial and final joint position $q_0$ and $q_f$, the total time $t_f$, the maximum velocity $qd_max$ and the number of interpolation points we want to use.
3. Once you have finished, you can run the code by executing: `python3 src/week5/scripts/trajectory.py`. This will plot the joint values and velocities of your trajectory.
4. If you are satisfied, you can test it on the real robot by 
   a. resetting the `arm_7_joint` position equal to 0.0 from the robot web interface.
   b. running: `python3 src/week5/scripts/trajectory.py exec`.
5. Compare the trajectory you have defined with the one that is actually executed by the controller.

![Screenshot from 2024-03-07 14-35-36](https://github.com/LCAS/RBT1001/assets/7307164/72aeaed5-ec02-4bbd-824e-4c4b59f60451)
![Screenshot from 2024-03-07 14-35-59](https://github.com/LCAS/RBT1001/assets/7307164/841e9e20-75fb-42a3-8dc6-6573ceb9679d)
