On VSCode, open the file `turtles_controller.py`. This is a template that is already pre-filled with some definitions and statements to make it easier to write your first ROS node.

## Define your node

## Subscribe to a topic

## Publish messages 

## Your Task
In this last part of the workshop, you will have to implement the code to control multiple turtles in the turtlesim. The code must:
- At the beginning, spawn 3 turtles at random <x,y> locations within the range 0 <= x/y <= 10. Each turtle should have a different pen colour.
- Prevents the turtles from moving outside the square window, and teleport them to a random location when they reach the border. 
  
- Implement a control algorithm for turtle2 and turtle3, so that they will both try to chase turtle1. 
  
- If any turtle collides with another turtle in their back with their head, the hit turtle will be killed and re-spawned in a random location. 

- Advertise a `/reset_controller` service that restarts the simulation and controller, i.e., clear everything and re-spawn 3 turtles at random locations. 

## FAQ
- *How do I teleport/kill/spawn a turtle?: inspect the `turtlesim` node from a terminal...*
- *How do I get the position of turtle1?: create a new subscriber to listen to its pose.*
- *How do I check the position of collisions (head or back)?: use the orientation of the turtles.*
