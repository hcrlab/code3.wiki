# Running Code3
## General
### How do I restart an RWS app?
In RWS, go to the home page and refresh the page.
"X" icons should appear next to the RWS apps that are open.
Click on the icons next to the apps you would like to close.
Although nothing will appear to happen, the apps are shutting down.
To start them up again, refresh the page once more, then click on the app name.

## Troubleshooting CustomLandmarks
### CustomLandmarks is running, but I get an error that says the `find_object` service does not exist.
If you run CustomLandmarks off the robot (as we describe in the instructions), you should make sure that the computer you run CustomLandmarks on can communicate with the robot and vice versa.
This problem can occur, for example, if you use a laptop that is on a wireless network that cannot connect to the robot.

## Troubleshooting PbD
### PbD actions don't work
PbD may not have launched properly.
When starting the `PbD actions` app, check the PR2 dashboard and make sure you see the message "Interaction initialized."
If you don't see it, make sure that you have launched CustomLandmarks *first*.
This is because PbD checks for a CustomLandmarks service on startup, and if it doesn't appear within five seconds, it shuts itself down.

## Troubleshooting CodeIt
### The `Stop` button doesn't appear when running a program.
We recommend running CodeIt in a separate tab, which can help with the websocket connection.
If the Stop button doesn't appear, you can just refresh the page and it should appear.

### CodeIt says "Failed to reset screen on program stop."
CodeIt is designed to be run in conjunction with a tablet interface representing the robot's face ([blinky](https://github.com/hcrlab/blinky)).
You should open up Blinky on the tablet and make sure it is connected (a yellow exclamation mark appears on the face if Blinky is not connected).
If it is not connected, make sure you are running the correct instance of Blinky (each robot has its own instance of Blinky) and refresh the page.