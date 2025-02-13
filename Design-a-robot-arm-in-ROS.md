The standard way to define a robot within the ROS ecosystem is with URDF.

## URDF main components
:information_source:  The Unified Robotics Description Format (URDF) is an XML specification to model multi-body systems, such as robotic manipulators and mobile robots. URDF is "unified" because allows to specify multiple properties:
- kinematic chain structure
- visual appearance (shape and colour)
- collision zones
- physical properties (dynamics, inertia, contact coefficients, etc)
- other elements, such as controllers and plug-ins

:information_source: The main elements (or tags) of interest are `<robot>`, `<link>` and `<joint>`, which are nested in a hierarchical structure. `<link>` and `<joint>` are *children* of the `<robot>` element, conversely `<robot>` is a *parent* of the other two elements.
```xml
<robot>
	<link>
		...
	</link>
	<link>
		...
	</link>
	<joint>
		...
	</joint>
</robot>
```
:information_source: Each `<link>` represent one part of the robot structure, and defines its properties (colour, shape, mass, etc).

:information_source:  Each `<joint>` defines how links are connected to one another.

## Create a simple robot with URDF

:arrow_forward: :desktop_computer: 1. In your editor, open the file `simple_robot.urdf.xacro` inside `RBT1001/src/week3/description/urdf/`. This is an empty file for now.


:arrow_forward: :desktop_computer: 2. Add two links and a joint pasting from the definition below:
```xml
<robot name="simple_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">
  <link name="world"/>
  <link name="base_link"> <!-- Each link should have a name to distinguish and refer to them -->
    <visual>
      <geometry>
        <box size="0.2 0.2 0.2"/> <!-- This specifies the shape of the link -->
      </geometry>
      <material name="base_material"> <!-- You need to give a name to the material -->
        <color rgba="0.5 0.5 0.5 1"/> <!-- This specifies the color of the link -->
      </material>
    </visual>
  </link>

  <link name="link_1">
    <visual>
      <geometry>
        <cylinder length="0.6" radius="0.1"/> 
      </geometry>
      <material name="link1_material">
        <color rgba="0 1 0 1"/>
      </material>
    </visual>
  </link>

  <joint name="fixed" type="fixed"> <!-- it's a fixed frame because we do not want the base to move -->
    <parent link="world"/>    <!-- parent, because in the chain sequence comes before the child -->
    <child link="base_link"/> <!-- This is the child, connected by the joint to the parent -->
  </joint>

  <joint name="base_to_link_1" type="continuous"> <!-- Continuous, meaning it can rotate without upper/lower limits -->
    <parent link="base_link"/>
    <child link="link_1"/>
  </joint>
</robot>
```  

:arrow_forward: :desktop_computer: 3. We can visualise the model by launching `ros2 launch week3 view_robot.launch.py description_file:=simple_robot.urdf.xacro`. We can also move the angle of the joint we defined by moving the slider in the `joint_state_publisher_gui` window. 

![image](https://github.com/user-attachments/assets/4991c68d-4aca-498e-b0b3-ed2ef2624beb)

:arrow_forward: :mag: Let's analyse the URDF definition to understand better why our robot is in the way shown.
1. We have a `world` link which is just a reference for where our robot should be anchored.
```xml
    <link name="world"/>
```
2. We defined the base of the robot as `base_link` to be a gray box-shaped component:
```xml 
    <link name="base_link">        <!-- Each link should have a name to distinguish and refer to them -->
        <visual>
            <geometry>
                <box size="0.2 0.2 0.2"/>  <!-- This specifies the shape of the link -->
            </geometry>
            <material name="base_material">                <!-- You need to give a name to the material -->
                <color rgba="0.5 0.5 0.5 1"/>              <!-- This specifies the color of the link -->
            </material>
        </visual>
    </link>
```
3. We defined a part of the robot arm as `link_1` to be a green cylinder:
```xml 
    <link name="link_1">
        <visual>
            <geometry>
                <cylinder length="0.6" radius="0.1"/>
            </geometry>
            <material name="link1_material">
                <color rgba="0 1 0 1"/>
            </material>
        </visual>
    </link>
```
4. :exclamation: Now, we have defined our joints. The first is fixing the robot base to the world (simply saying that our robot base does not move):
```xml
    <joint name="fixed" type="fixed">  <!-- it's a fixed frame because we do not want the base to move -->
        <parent link="world"/>  <!-- parent, because in the chain sequence comes before the child -->
        <child link="base_link"/>  <!-- This is the child, connected by the joint to the parent -->
    </joint>
```
5. :exclamation: And, we define how the arm moves with respect to the base:
```xml
    <joint name="base_to_link_1" type="continuous">        <!-- Continuous, meaning it can rotate without upper/lower limits -->
        <parent link="base_link"/>
        <child link="link_1"/>
    </joint>
```
   **continuous** here essentially means that it is a rotational joint.

