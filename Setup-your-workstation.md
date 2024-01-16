The following are the instructions to setup your PC so that you are ready to do the workshop tasks for this workshop. **These instructions should be repeated at every new session**, for two reasons:
- the lab PCs are setup to delete all data and installations at every reboot
- we update the code in this repository weekly, hence to be sure you are always working with the most up-to-date code.

## 1. Clone the repository

1. Open a terminal (e.g., Alt+F2, type `gnome-terminal`, press Enter)
2. Execute the following command: `git clone https://github.com/francescodelduchetto/RBT1001.git`
3. Execute: `cd RBT1001`

## 2. Open the ROS2 container
The system configuration for writing and executing ROS code is already setup for you in a Docker container which is directly importable into your VS Code workspace. This will avoid you executing many additional steps the you will need instead to perform if you want to run it on your PC.

1. Open VS Code (e.g., Alt+F2, type `code`, press Enter)
2. Click on the blue icon in the bottom left corner 
     <img width="59" alt="image" src="https://github.com/francescodelduchetto/RBT1001/assets/7307164/adc84af7-daa9-4470-a550-06e017a5cf2c">

3. Select "Open Folder in Container..."
4. Select and Open the folder RBT1001

The first time you perform this, it will download and compile the ROS system and all the dependencies; therefore, it will take quite some time. 

## 3. Connect to VNC (Graphical Interface)

1. Click on the VNC extension in VSCode:
 
   <img width="59" alt="image" src="https://github.com/LCAS/ros2-teaching-ws/assets/1153084/8f41fd58-c41d-440a-afb9-099504369be4">

2. Add a VNC server, as `localhost:5901` if it's not there yet

   <img width="353" alt="image" src="https://github.com/LCAS/ros2-teaching-ws/assets/1153084/a6e83e80-f981-42bb-80bd-21aca6f53bde">

3. Click Connect, and when prompted for a password, enter `vscode` (VNC insists on a password)

   <img width="358" alt="image" src="https://github.com/LCAS/ros2-teaching-ws/assets/1153084/89657b1c-bb67-4731-8747-ed5ba9a9ebb2">


