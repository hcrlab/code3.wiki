CustomLandmarks is a build-your-own 3D object detector.
It lets you define partial 3D models of objects or scene parts that the robot can later locate in new scenes.
One unique aspect of the system is that landmarks do not have to be objects.
They can just as easily represent parts of the scene or even the lack of objects, such as a doorknob or an empty patch of a tabletop.
You can learn more about the CustomLandmarks system in the paper, [Programming by Demonstration with User-Specified Perceptual Landmarks](https://arxiv.org/abs/1612.00565).

In this tutorial, we will use CustomLandmarks to program the robot to pick a can off a table and place it in a box.
As in [[Tutorial:-Create-a-simple-action]], we assume you are using a wireless microphone for voice commands.

# Create the action
Say ***Create new action***.

# Create the landmark
All custom landmarks needs to be created before demonstrating the keyframes that reference them.
Usually it suffices to create the landmark before demonstrating any keyframes.

Relax one of the robot's arms by saying ***Relax right arm***.
As you move the arm, the robot's head should follow the gripper.
In this way, you can point the robot's head at the custom landmark.
Once in place, say ***Freeze head***.
Now, the head should stay in place even as you move the arm away.

Now say, ***Record custom landmark***.
In Rviz, you should see a transparent, blue box.
Drag the arrows of the box to and use it to surround the landmark of interest.
By default, we assume custom landmarks are tabletop objects.
In that case, you should exclude the tabletop from the box, or else the robot won't recognize the landmark later.
If your custom landmark is not a tabletop object, then you can make the landmark as you please.

Once you are satisfied with your box, go to the terminal window in which you ran `object_search.launch`.
You should see a prompt in the terminal to give the landmark a name (e.g., "Can").
Once you type a name and press enter, the landmark will be saved to MongoDB under that name.
In Rviz, you will see the landmark as a green box.

# Demonstrate the action
Now, save a sequence of keyframe poses in which the robot's gripper moves to the can, grasps it, and then drops it into the box.

# Check reference frames
A gripper pose is defined relative to some reference frames.
If there are no landmarks, then all poses are relative to the robot's base (note that this does not account for the position of the robot's torso).
If there are landmarks, then a gripper pose may be defined relative to the landmark's pose.
This means that if the landmark's position differs in the future, the gripper pose will adjust with it.
In this way, the robot can, for example, pick up the can even as the can's position on the table changes.

When a keyframe is demonstrated, the robot will define the gripper pose relative to the robot's base if it is not close to any landmarks.
If the gripper is within a foot or so of a landmark, then its pose will be defined relative to the landmark's pose.
In Rviz, this is visually represented as a yellow arrow pointing from the gripper to the landmark.

Sometimes the heuristic above will not be correct.
If a gripper pose should be relative to a landmark's pose, then right click on the gripper pose in Rviz, hover over *Reference frame*, and select the landmark's name.
If a gripper pose was defined relative to a landmark, but should not be, right click on the gripper in Rviz, and set the *Reference frame* to *base_link*.
You can also right click on an arrow to change a gripper pose's reference frame.

# Execute the action
Once you are done creating the action, you can rename and execute the action as described in previous tutorials.

Try moving the can so that is out of the robot's reach and execute the action.
The robot should make an error sound and/or shake its head.
In Rviz, you should see that the gripper poses relative to the landmark turn grey.
This indicates that these poses are unreachable.

If you take the object away, the robot will also fail to execute the action because it needs to locate at least one instance of each landmark.

# Tips
## Designing custom landmarks
When setting the box around the landmark, you are not just capturing the points inside of it -- you are also defining the region of empty space that is expected to be around the points.

The key to making a good landmark is that the landmark must have a unique shape in the scene.
Otherwise, there will be lots of false positive matches for your landmark.
CustomLandmarks does not currently use color information, so it only uses shape and empty space information to find the landmark in the scene.
The system can handle a certain amount of rotation (e.g., 90 degrees in one direction) if that leads to a really good shape match.

Additionally, CustomLandmarks works fairly slowly for landmarks larger than a typical household object (e.g., a box of crayons).
Think about the minimize size landmark you need that is unique to the scene.

## Tuning parameters
There are several ROS parameters that you can use to trade off speed, precision, and recall.
These parameters are set in `object_search.launch` and can be modified at runtime.

Listed roughly in order of importance:
- `is_tabletop`: This turns on a speed optimization where the system removes the table from the scene. If your landmark is not a tabletop object, this should be set to false.
- `fitness_threshold`: This represents the error threshold to accept a match as a landmark. It is the main parameter to use to trade off between precision and recall. A lower value will lead to greater precision and lower recall.
- `sample_ratio`, `max_samples`, and `num_candidates`: These parameters determine how many points in the scene are sampled: `min(sample_ratio*n, max_samples)`. `num_candidates` is a relic of previous code and will eventually be removed. In the meantime, its value should always be the same as `max_samples`.
- `min/max_x/y/z`: The scene is cropped to a box with these dimensions, in the frame of the robot's base (/base_link).
- `leaf_size`: This represents the leaf size when voxelizing the scene. Setting it to a smaller value results in the system working with a more accurate scene representation, but at the cost of increased speed.
- `nms_radius`: Non-max suppression radius, used to choose the one landmark when two matches are close to each other, which usually signals a duplicate match. Setting this higher means that matches farther away will be eliminated if they are not the best match. Setting it higher can lead to better precision if it helps to eliminate duplicates, but can also eliminate true matches if your landmark happens to be small and prevalent.
- `num_threads`: Number of threads to use when analyzing matches. A higher number speeds things up to an extent, but setting it too high can lead to the system crashing.
- `sigma_threshold`: The system does a statistical test to see if one of the matches has a score a certain sigma away from the mean of all the candidate matches it considered. In practice, this isn't a high-precision test. To reduce its influence, we set it to a very high value like 8.