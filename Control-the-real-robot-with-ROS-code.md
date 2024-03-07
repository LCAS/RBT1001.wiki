Make sure you are connected to the robot's network for this part of the workshop.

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
7. 