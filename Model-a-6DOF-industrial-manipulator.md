## Task 3:
For this task, you will have to write the URDF that model the FANUC CR-7iA manipulator. The position of joint frames (distances are in cm), axes of rotation and their direction are shown in the following picture:

![fanuc_frames drawio](https://github.com/LCAS/RBT1001/assets/7307164/a977d5aa-23dc-43a9-84ff-45e358334c1c)

To help with the directions of rotation, use the Roll-Pitch-Yaw angles as reference:
![rpy](https://github.com/LCAS/RBT1001/assets/7307164/4bd460ce-3c1f-4f5f-b5bb-693f95085240)


- If you open the file `src/week2/description/urdf/6dof.urdf.xacro` you will have a skeleton urdf for this robot that needs to be completed by inputting the correct joints as above. You can assume that the `base_link` frame is on the `world` frame.

- **Note:** you can launch the visualisation node via: `ros2 launch week2 view_robot.launch.py description_file:=6dof.urdf.xacro`

- **Note:** Each Link has a 3D mesh object specifying its geometry. In this case, we are lucky because this is provided by the manufacturer and we can render a realistic robot.

- **Note:** Each joint is *revolute* and for each we need to specify the joint limits and velocity. Values are already provided in the file based on the manufacturer specifications: 

  ![Screenshot from 2024-02-06 10-46-50](https://github.com/LCAS/RBT1001/assets/7307164/4ffb61e3-6bc2-438e-a756-955227824477)
