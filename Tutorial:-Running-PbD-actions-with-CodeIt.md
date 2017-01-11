# Create a CodeIt program
In RWS, click on *CodeIt!* in the left side menu.
Click *Create new program*.

# Run a PbD action
In the *Robot arm and hand* menu, select `run PbD action` and drag it into the main workspace.
From the dropdown list of actions, select the action you would like to run.

If the action uses custom landmarks, then at execution time, the robot will automatically move its head to point where the landmark was last found or defined.
It will repeat this for every custom landmark in the action.
This means you do not need to point the robot's head in a particular direction beforehand.

When the program execution reaches the block, the robot will execute the action.
The `run PbD action` block returns a boolean success value.
This returns false if the action could not be executed.
An action fails if the robot can't locate a custom landmark used in the action, or if the robot can't reach a pose (usually because a custom landmark is too far away).

# Run the program
To run the program, press the green *Run* button at the top of the interface.
Once running, the button should become a red *Stop* button.
Pressing this button will stop the program execution.
However, if the robot is in the middle of executing a PbD action when the program is stopped, it will finish executing the action before stopping.