On VSCode, open the file `turtles_controller.py`. This is a template that is already pre-filled with some definitions and statements to make it easier to write your first ROS node.

## Task
In this last part of the workshop, you will have to implement the code to control multiple turtles in the turtlesim. The code must:
- At the beginning, spawn 3 turtles at random <x,y> locations within the range 0 <= x/y <= 10. Each turtle should have a different pen colour.
- Prevents the turtles from moving outside the square window range of <0,0> and <10,10>, by teleporting them in a random location.
- Implement a control algorithm for turtle2 and turtle3, so that they will both try to chase turtle1.
- If any turtle hits another turtle in their back with their head, the hit turtle will be killed and re-spawned in a random location. 


## Define your node

## Subscribe to a topic

## Publish messages 