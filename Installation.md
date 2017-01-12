Code3 consists of three components: CustomLandmarks, CustomActions, and CodeIt.
It evolved as a synthesis of multiple codebases, so installing it is currently an involved process.
In the future, we hope to streamline the process.

Code3 runs on web browsers using the Robot Web Server (RWS) framework.
RWS is a server and a frontend that allows you to create and upload "apps" to your robot.
Each of the components of Code3 is a separate app on RWS.

# Epic install script
You can try to install Code3 using the script [install_code3.sh](https://github.com/hcrlab/code3/blob/master/install_code3.sh).
This is a very simple install script that just automates the installation directions described below.
You should look it over carefully before running it.
If in doubt, just follow the instructions below.

The install script is opinionated in a few areas:
- You must be running ROS Indigo on Ubuntu 14.04
- Git repos will be cloned over HTTPS instead of SSH. If you want to clone everything over SSH instead of HTTPS, remove the first and last commands of the script.
- Catkin packages for Code3 will be installed in `~/catkin_ws_indigo`.
- It will install the latest version of [Google Test](https://github.com/google/googletest) on your system and store the source in `~/local/googletest`.
- It will install all of the software described in the installation directions below (MongoDB, Meteor, Node, catkin tools, etc.)

# Install dependencies
If you do not want to use the install script above, then you can manually install Code3 by following these instructions.
These instructions assume you already have ROS Indigo installed on Ubuntu 14.04 and have a catkin workspace in `~/catkin_ws_indigo`.

We recommend using [wstool](http://wiki.ros.org/wstool) and [catkin_tools](https://catkin-tools.readthedocs.io/en/latest/) with ROS.
```
sudo apt-get install python-wstool
sudo apt-get install python-catkin-tools
cd catkin_ws_indigo
wstool init src
catkin init
```

Next, install Node.js.
We recommend using [nvm](https://github.com/creationix/nvm), because running CodeIt requires juggling two versions of Node.
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash
nvm install node
nvm install 0.10.40 # Used for the CodeIt backend.
nvm use node
```

You will also need MongoDB, pymongo, and Meteor:
```
sudo apt-get install mongodb
sudo pip install pymongo
curl https://install.meteor.com/ | sh
```

# Install/build Code3
Copy the `pr2.rosinstall` into the `src` directory of your catkin workspace, then run `wstool up -j8`.
This downloads all of the code for Code3, plus some other stuff that is not strictly necessary (again, we hope to streamline this in the future).

CodeIt is special because it uses Git submodules.
Delete it and clone it recursively.
```
cd ~/catkin_ws_indigo/src
rm -rf code_it
git clone git@github.com:hcrlab/code_it.git --recursive
```

Next, run `rosdep` to install the needed dependencies:
```
cd catkin_ws_indigo
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro=indigo -y
```

Finally, we can compile the code.
This should take a few minutes:
```
catkin build
```

## Common build errors
**MoveIt errors**:
If you have a MoveIt-related build error, try installing all the available MoveIt packages with `sudo apt-get install ros-indigo-moveit-*`.

**GMock errors**:
If you get a bunch of gmock errors, then the system version of gmock doesn't match with the version of gmock expected by the [rapid](https://github.com/jstnhuang/rapid) library.
See the rapid library's README to see how to install the latest version of gmock.

# Configure Robot Web Server (RWS)
The [RWS Wiki](https://github.com/hcrlab/rws/wiki) has instructions on how to configure RWS.
Make sure to build the frontend using `gulp`.
As part of the .rosinstall file, you already downloaded some RWS apps.
In this case, just configure the "RWS workspace" to be the same as your normal catkin workspace (`~/catkin_ws_indigo`).

You will need to configure a "bringup file" for your robot.
This can be a simulated robot.
You also want to put nodes that multiple apps need.
See [our bringup file](https://github.com/hcrlab/rws/blob/master/launch/rws.launch) as an example.

# Build the web frontends
All of our web frontends are built with Polymer.
They all manage their dependencies using bower.
Some of these apps were built using the Polymer Starter Kit, while some of them were built with the newer Polymer CLI.
To make sure you have all the tools available, run:
```
nvm use node
npm install -g yo bower gulp grunt-cli polymer-cli generator-polymer
```

For CodeIt, build the blocks first:
```
cd ~/catkin_ws_indigo/src/code_it/frontend/app/blockly
python build.py
```

The procedure to build each web application is the same:
```
cd frontend
bower install && npm install
gulp
```

If this fails because there is no gulpfile, then the app was built with the newer Polymer CLI, so the procedure is slightly different:
```
cd frontend
bower install && npm install
polymer build
```

Here are all the web applications you need to run this process for:
- blinky
- code_it
- rws (if you haven't already)
- rws_landmarks
- rws_pr2_pbd

# Build the CodeIt backend
CodeIt has a backend written with Meteor (a Node.js framework) that needs to be build separately.
[See the CodeIt README for installation instructions.](https://github.com/hcrlab/code_it)
Note that building the CodeIt *backend* requires Node v0.10.40, while building the CodeIt *frontend* requires any recent version of Node (e.g., 5+).
This is why we recommended using `nvm` to easily swap between versions of Node.

You should have already installed an implementation of the CodeIt API for the PR2 (`code_it_pr2`).
Support for the Fetch robot is forthcoming.
You can also use CodeIt with the Turtlebot 2, see [code_it_turtlebot](https://github.com/hcrlab/code_it_turtlebot).

# Running Code3
Read the [user guide](https://github.com/hcrlab/code3/wiki/User-guide) for information on running and using Code3.