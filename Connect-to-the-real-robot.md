In this workshop you are going to use a real manipulator and control it with your implemented code. 

## 0. Setup - NOTE: Slightly different than usual! 
### If you are cloning for the first time:
**If you are on a Windows PC the following two additional steps are required:**

   - Open a terminal(e.g., window's powershell), type `git config --global core.autocrlf false` and press Enter
   - Make sure docker is running by launching the docker desktop application

Then:
1. Open a terminal (e.g., window's powershell)
2. Execute the following command: `git clone -b tiago https://github.com/LCAS/RBT1001.git`

### If you already have a local copy:
1. Open a terminal (e.g., window's powershell)
2. Locate and move to the RBT1001 folder on your system; e.g. `cd /home/computing/RBT1001`
3. Pull the latest changes: `git pull`
4. **Checkout the tiago branch `git checkout tiago`**

### Open VSCode and when it asks for the selection of the devcontainer to build select `lcas-ros2-teaching-tiago-viz`.
![Screenshot from 2024-03-21 15-03-07](https://github.com/LCAS/RBT1001/assets/7307164/ffbb4764-d2d0-4aa5-8c47-a06c926d2a0b)


### Now you should launch the webcontainer on VSCode as usual (https://github.com/LCAS/RBT1001/wiki/Setup-your-workstation#2-open-the-ros2-container)

## 1. TIAGo - mobile manipulator
The robot has a mobile base allowing it to navigate in an environment, an arm for manipulation tasks and various human-robot interaction capabilities.

<img width="350" alt="image" src="https://github.com/LCAS/RBT1001/assets/7307164/6e4b3bda-5f20-4f48-a182-effde780d6d3">
<img width="559" alt="image" src="https://github.com/LCAS/RBT1001/assets/7307164/74c953ab-43e1-435e-948c-825062511237">

The arm is 7 DOF, with the last 3 joints part of a spherical wrist.

### See some examples from University of Lincoln Robotics Competition Team with TIAGo Robot:
<a href="https://youtu.be/zEL17HMVihI/" target="_blank">![Screenshot from 2024-03-07 09-05-08](https://github.com/LCAS/RBT1001/assets/7307164/c5a4b2dd-fbd3-477a-87cc-27a9908560bc)</a>

### Open the robot control interface

1. Check that the setup step above has terminated and the webcontainer is up and running.
2. Open all the intruction pages for this workshop in multiple tabs in your browser now, you will not have internet connection anymore after the next step.
2. Disconnect the ethernet cable of your PC and insert it in an available port in the eth switch connected to the robot.
3. Open a new browser tab, and type the following address: http://tiago-89c.network.uni:8080. 
4. Browse the various panels (left sidebar) but **don't press any other button if not explicitly requested by the instructions or the lecturer!!**.

This interface enables you to monitor the state of the robot and perform diagnostic tasks.

### Move the robot joints 
The control panel allow you to view in real-time the state of the joints of the robot and to move them singularly.

1. Open the "Control Joint" tab from the left sidebar
2. Notice how the head joints move due to the "Alive" default behaviour
3. Try changing the joint angles of the last the joints (**!!alternate between your colleagues and do not send commands at the same time!!**)

The internal joint controller checks that the joint limits of the command sent are respected and **checks for self-collisions but not for collisions with obstacles**. If the command sent violates any limit or collision constraints it is not executed.

### Execute a scripted trajectory
1. Open the "Movements" tab.
2. **One at a time** launch  "Wave" command.
3. **One at a time** launch the "Home" command to send the arm to the starting position.
 
These scripted trajectories are simply defined as sequences of joint states positions:
```yaml
      home:
        joints: [torso_lift_joint, arm_1_joint,
        arm_2_joint, arm_3_joint, arm_4_joint, arm_5_joint,
        arm_6_joint, arm_7_joint]
        positions: [0.25, 0.20, 0.35, -0.20, 1.94, -1.57, 1.37, 0.0,
                    0.18, 0.20, -1.34, -0.20, 1.94, -1.57, 1.37, 0.0,
                    0.15, 0.20, -1.34, -0.20, 1.94, -1.57, 1.37, 0.0]
        times_from_start: [0.5, 4.0, 7.0]
        meta:
          name: Home
          usage: demo
          description: 'Go home'
      wave:
        joints: [arm_1_joint,
        arm_2_joint, arm_3_joint, arm_4_joint,
        arm_5_joint, arm_6_joint, arm_7_joint]
        positions: [0.09, -0.679638896132783, -3.1087325315620733, 2.0882339360702575, -1.1201172410014792, -0.031008601325809293, -2.0,
                    0.09, -0.7354151774072313, -2.939624246421942, 1.8341256735249563, -1.1201355028397157, -0.031008601325809293, -2.0,
                    0.09, -0.7231278283145929, -2.9385504456273295, 2.18, -1.1201355028397157, -0.031008601325809293, -2.04,
                    0.09, -0.7354151774072313, -2.939624246421942, 1.8341256735249563, -1.1201355028397157, -0.031008601325809293, -2.0]
        times_from_start: [0.0, 1.0, 2.0, 3.0]
        meta:
          name: Wave
          usage: demo
          description: 'wave'
```

