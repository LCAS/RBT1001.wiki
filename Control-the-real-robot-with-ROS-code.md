
## Visualising the Joint state in real-time

1. Open a new terminal in VSCode
2. Check that you can in fact *ping* the robot: `ping 10.68.0.1`. If this is not successful, please check your eth connection or restart the network manager.
3. Launch the connection script: `./src/week5/scripts/connect_tiago.sh 89 1`. If it is successful, you should see the following output:

   TODO
4. Open a new terminal, and launch: `sr1 && roslaunch plotjuggler_ros plotjuggler.launch`.
5. Open the the VNC window in a browser, and you should see the following:
  
 TODO
6. Click "Cancel" and the plotting interface will appear (right-click on the right bottom panel and "Maximize" the window to see if properly):
   
TODO

   **Note: if the plot area is all black like in the picture above, open "App" > "Preferences" and disable "OpenGL". Then close and relaunch the application again.**
7. Click on the "Load data window/plots layout" icon on the top-left side, and load the configuration file `/workspaces/RBT1001/src/week5/config/plots_conf.xml`

TODO

8.When asks for "Start the previusly used..." select "Yes"; then filter and select the ROS topic `/joint_states`; click Okay.
  
  TODO
9. At this point, you should see two plots that are showing the position (top plot) and velocity (bottom plot) of all the robot arm joints. Increase the buffer size to 15 seconds on the left side bar. If the plot does not update in real-time click the "Start" button on the left-hand side. 

TODO

10. Launch again the "Wave" and "Home" commands (**One at a time**) and check the joint position and velocity trajectories. You can click the pause icon (not the "Stop" button) to pause the data stream and better observe the recorded data.

TODO