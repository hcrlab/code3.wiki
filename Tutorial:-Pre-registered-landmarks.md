Normally, if the robot finds multiple instances of a landmark while running a PbD action, it will execute the action with the landmark that was detected with the lowest error score.
In practice, that can be an arbitrary choice.
Instead, we can direct the robot to execute an action with a particular landmark, i.e., we are *pre-registering* the landmark.

## Tutorial setup
Suppose we have an action that pokes a glue bottle:

![image](https://cloud.githubusercontent.com/assets/1175286/21835279/8ad1407e-d770-11e6-8d74-35b168eff958.png)

There are two glue bottles on the table, one higher than the other.
Suppose we want the robot to always poke the uppermost bottle.

## Reading and interpreting landmark locations
We can figure out the positions of the bottles, relative to the robot, using the `find custom landmark` block:
![image](https://cloud.githubusercontent.com/assets/1175286/21835297/bdf860cc-d770-11e6-82ad-183523d597a8.png)

The coordinates are in units of meters and are in the frame of the robot's base (/base_link).
This coordinate frame is located on the floor under the center of the robot.
- +x points to the front of the robot, -x points to the back
- +y points to the left, -y points to the right
- +z points above the ground, -z points below the ground

## Finding custom landmarks
You can find any custom landmark that was created for any action.
To know what custom landmarks are part of what actions, click on the action name in the `PbD actions` app.

`find custom landmark` returns a list of locations where the landmark was found, or the empty list if none were found.
We can iterate through this list and find the one with the largest *z* value, which is the uppermost bottle.

## Finding the uppermost bottle
The standard library should have some kind of argmax loop pre-written for you:

![image](https://cloud.githubusercontent.com/assets/1175286/21835409/90db93a6-d771-11e6-93c8-68c60dabe14a.png)

## Pre-registering the uppermost bottle
To pass the uppermost bottle to the action, click on the blue gear in the `run PbD action` block:

![image](https://cloud.githubusercontent.com/assets/1175286/21835427/b33f5f68-d771-11e6-9460-ac1cb4fa6f29.png)

Drag the *landmark* block from the left side of the flyout to the *pre-registered landmarks* block on the right:

![image](https://cloud.githubusercontent.com/assets/1175286/21835441/d593086c-d771-11e6-8f0c-e6e061190a29.png)

Finally, pass in the uppermost bottle into the action, as shown below:

![image](https://cloud.githubusercontent.com/assets/1175286/21835468/15d6470e-d772-11e6-9448-b249702c3710.png)

This will lead the robot to always poke the uppermost bottle in the scene.
Note that if an action has multiple custom landmarks, all the landmarks can be pre-registered.