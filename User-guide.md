## Installation
Following the [installation instructions](https://github.com/hcrlab/code3/wiki/Installation) if you haven't installed Code3 already.

## Starting the software
### 1. Start the robot by visiting RWS
To run the system, start RWS by running `python development_server.py` (inside the RWS src directory).
This should start the robot (or simulated robot) as configured in your RWS secrets.py.
Or, if you have deployed RWS on your robot, just visit the URL for the robot.

### 2. Desktop software
Start the **dashboard** for your robot (e.g., the PR2).
The `setrobot` command comes from the [recommended .bashrc](https://github.com/hcrlab/wiki/blob/master/development_environment_setup/recommended_bashrc.md):
```
setrobot c1
rosrun rqt_pr2_dashboard rqt_pr2_dashboard
```

Next, start **CustomLandmarks** in its own terminal:
```
setrobot c1
roslaunch rapid_perception object_search.launch --screen
```

Make sure to pass in `--screen`.
When you create a custom landmark, this process will prompt you to type in a name via standard input.
In the future, we hope to create a better interface for naming landmarks so that CustomLandmarks can be rolled into its own launch file.

Run the **PbD frontend**, which includes a visualization of CustomLandmarks and PbD, with:
```
setrobot c1
roslaunch pr2_pbd_interaction pbd_frontend.launch
```

The PbD frontend accepts voice commands as an alternative to pressing buttons for the same commands in the interface.
Plug in a wireless microphone and test the microphone by saying "Test microphone."
The robot should beep and nod its head.

### 3. Run RWS apps
Finally, click on the **PbD actions** app in the side menu to start CustomActions.
Look in the dashboard for the message, "Interaction initialized."
This tells you that the PbD backend launched successfully.

Then, middle-click on the **CodeIt!** app to open CodeIt in a new tab.
Look in the dashboard for the message, "CodeIt! for the PR2 is ready."
This tells you that the CodeIt backend launched successfully.