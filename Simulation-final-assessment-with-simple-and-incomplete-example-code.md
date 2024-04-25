In this workshop we are going to try and put everything that we have learned so far into a single program that can execute the Final Assessment tasks. This will require being able to code with ROS 2, transforming between different coordinate frames, analysing and computing kinematics, and computing joint trajectories.

**The main tasks that your code needs to achieve are:**

  **1. get position of task objects A B C**

  **2. find joint configurations reaching the 3 objects with end-effector**

  **3. plan trajectories according to task instructions**

  **4. execute trajectory with grasping actions**

# Setup
0. if not already present, clone the repo: `git clone https://github.com/LCAS/RBT1001.git`

   **NOTE: If you are on a Windows PC the following two additional steps are required before cloning:**

      - Open a terminal(e.g., window's powershell), type `git config --global core.autocrlf false` and press Enter
      - Make sure docker is running by launching the docker desktop application

 1. Open a terminal and move to the RBT1001 folder; for example: `cd ~/RBT1001`
 2. `git checkout tiago-gazebo`
 3. Now open the folder in VSCode and launch the webcontainer as usual.

# Starting everything

## To start the simulation and RVIZ:
1. Open a terminal and launch `ros2 launch tiago_gazebo tiago_gazebo.launch.py moveit:=true` to start the simulation.
2. Open the noVNC window with your browser. You should see the simulation of the robot running
3. Launch rviz in another terminal for visualising the trajectories you plan before execution: `rviz2 -d src/week8/config/display_traj.rviz`

## To start the assessment demo code
There is a script that will be used also for your assessment that spawn three objects in space. These are the `A`, `B` and `C` objects that your robot need to reach and grasp based on the task you have been assigned.

1. Open a new terminal, launch `python3 src/assessment2/scripts/spawn_objects.py`

This code creates virtual objects in gazebo, and also broadcasts the objects frames (frames `A`,`B`,`C`) with respect to the robot's `base_frame`. 

You should see them both in gazebo and rviz:
![image](https://github.com/LCAS/RBT1001/assets/7307164/dd40f4b2-0a22-41e6-8355-6fa2b2975506)

### Note: every time you relaunch  the script, it will respawn the three objects in a randomised location. 

# Obtaining taget object positions

Given that the `spawn_objects.py` script advertises the frames of the objects w.r.t. the `base_frame`, their pose can be retrieved using the `tf2 functionalities as seen in [Week 2](https://github.com/LCAS/RBT1001/wiki/The-ROS-TF-tree). 

If you open the code `week9/scripts/example_assessment_task.py`, you will find an example of retrieving an object pose with respect to the `arm_1_link` frame.


# Computing inverse kinematics 

## The following is the arm in the zero configuration (all the joints have value = 0.0):

![Image](https://github.com/LCAS/RBT1001/assets/7307164/fa3f0940-d5bd-4326-b7cf-77efc5abe058)

### Note: The code does not take into account joint limits and self-collisions. 
###  1. How would you improve it to consider limits and self-collisions? 
###  2. How can you alternative joint configurations to achieve the task?

# Using the gripper


# Computing the trajectories

Once you have found a suitable 