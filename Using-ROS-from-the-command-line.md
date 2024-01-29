## General
ROS 2 relies on the notion of "workspaces" as the locations where the code and configurations are stored. In ROS 2 you can have multiple workspaces active concurrently. ROS workspaces are created and built using the `colcon` tools that are callable from a terminal.

For this module, you will **not** learn how to create and build workspaces because we want you to focus more on the theoretical aspects of the fundamentals of robotics. You are going to use ROS 2 as a tool to implement the theory. 

**Important: anytime we will ask you to modify a source code, a configuration or description file in ROS, for this and future workshops, you will need to re-build the workspace.** To facilitate this task, we have created a utility function in your ROS environment that does that automatically for you. **To built, you simply need to run `rebuild` from a terminal.** You will see the output of building the workspace, and possibly some warning or errors. If you see warnings, it is usually fine; if you see errors, you have done something wrong and the workspace has not been built correctly.

## Nodes
### Launching
To launch an executable, a node usually, the template to follow is: 
```bash
ros2 run <package_name> <executable_name>
```

For example, try:
```bash
ros2 run turtlesim turtlesim_node
```
If you open the VNC window, you will see that the turtlesim window has appeared. 

![Screenshot from 2024-01-29 17-27-45](https://github.com/LCAS/RBT1001/assets/7307164/758ae5bf-6110-4358-92e5-7979b24ad039)

Now open a new terminal, without closing the previous, and launch: 
```bash
ros2 run turtlesim turtle_teleop_key
```
Following the instructions you will be able to teleoperate the turtlebot.

### Inspecting
Open a new terminal, and launch:
```bash
ros2 node list
```
This will show the two nodes that you have launched before. If you go back to one of the previous terminals, kill a node (Ctrl+c followed by Enter), and list the nodes again you will see that the list has been updated.

To explore all the connections that a node has within the ROS graph, you can launch:
```bash
ros2 node info <node_name>
```

## Topics

## Services

## TF