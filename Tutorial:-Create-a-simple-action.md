In this tutorial, we will program and execute a simple action that makes the robot wave.
Make sure you have started the software according to [[Tutorial: Starting the Code3 software]].
This tutorial assumes you are using the wireless microphone to send voice commands.

# Create an action
To create a PbD action, say ***Create new action***.
The robot should make a sound and nod its head.

## Saving poses
For most actions, we recommend saving an initial, "neutral" pose with the arms to the side where they do not block the robot's view.
However, this is probably not necessary for the robot to do a wave.

The robot's arms are held stiffly in place by default.
Relax one of its arms by saying ***Relax right arm***.
This will allow you to move the arm freely.
Once relaxed, you can command the robot to hold its arm in place by saying ***Freeze right arm***.

Then, move the robot's arm to an outstretched waving position and say ***Save pose***.
This will save the gripper poses as a keyframe of the action.
Move the arm to another waving position and say ***Save pose***.
Repeat this for as many poses as you want to create.

## Opening or closing the grippers
To open or close one of the robot's grippers say, ***Open right hand*** or ***Close left hand***.
Note that opening or closing the gripper automatically saves a keyframe of the pose, which the robot moves the gripper to before opening or closing it.
Thus, it is unnecessary to say ***Save pose*** and then, without moving the gripper, ***Close right hand*** -- just saying ***Close right hand*** accomplishes the same outcome.

## Other commands
You can say, "Delete last step" to delete the last keyframe you created, or ***Delete all steps*** to delete all the keyframes in the current action.
You can also say, ***Previous action*** to edit the previous action you created, if any.
Creating keyframes will append them to the end of the action.
If you are in a previous action, say ***Next action*** to edit the next action.

# Give the action a name
In RWS, go to the **PbD actions** app by clicking on it in the sidebar.
You should see an action named *Untitled action [timestamp]*.
Click *Edit* and rename the action to "Wave."

# Execute the action
You can execute the action in three different ways.

1. Say ***Execute action***.
2. In PbD actions, click *Edit* and then *Execute*.
3. In CodeIt, create a new program. Under the *Robot arm and hand* menu, drag a `runPbdAction` block into the workspace and select your action from the dropdown menu. Then click *Run*.