The tf system in ROS keeps track of multiple coordinate frames and maintains the relationship between them in a tree structure.

## Visualising the TF

:arrow_forward: :desktop_computer: 1. Launch the visualisation of our 6 Degree of Freedom (6DOF) arm: `ros2 launch mecharm slider_control.launch.py`
:arrow_forward: :desktop_computer: 2. Untick the `RobotModel` option on the left sidebar to remove the robot visualisation
    ![untick](https://github.com/user-attachments/assets/93a3cb7b-8a33-42d5-bf56-e86d86f7335e)


You should now see a schematic 3D representation of all the robot links and their reference frames.

Here, the x, y, and z axes of each frame are represented by red, green, and blue lines respectively. The parent-child relationship between the coordinate frames is shown through an arrow (purple pointer tip) pointing from the child to its parent frame.

## Compute transformations between frames

From a terminal window, you can visualise the computed transformations between any two frames in the TF tree. The general command is in this form:
```bash
ros2 run tf2_ros tf2_echo <source_frame> <target_frame>
``` 

For example, let's visualise the transformation between the base of the robot and the final end effector frame:

```bash
ros2 run tf2_ros tf2_echo base_link tool_link
```
and you'll see something translation and rotation parameters, also represented as an homogeneous transformation matrix:
```
At time 1707135675.157117663
- Translation: [1.332, 0.200, 1.811]
- Rotation: in Quaternion [0.000, 0.934, 0.000, 0.357]
- Rotation: in RPY (radian) [3.142, 0.730, 3.142]
- Rotation: in RPY (degree) [180.000, 41.832, 180.000]
- Matrix:
 -0.745  0.000  0.667  1.332
  0.000  1.000  0.000  0.200
 -0.667  0.000 -0.745  1.811
  0.000  0.000  0.000  1.000
```

***
**Try it yourself:**
Check how translation and orientation changes when you move the robot's joints. Can you identify the elementary transformations you have seen in class?
<img width="1000" alt="image" src=https://github.com/LCAS/RBT1001/assets/7307164/c68f8860-e680-4b4d-a885-9a6e7330cb45>

***
