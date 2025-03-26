# A gentle introduction to R1
This repo is supposed to contain information on the robot R1 and how to get started with it in a hopefully straightforward way.

## 1. Architecture of the robot
Let's start by describing the architecture that builds up the robot, which is composed by 3 main computational units, respectively placed in the base, in the torso and in the face of R1. In order to make the whole robot work, we need these 3 devices communicate with each other reliably. For this purpose, the YARP software platform is already installed in all the devices. YARP provides utilities to make the devices exchange information, in addition to modules for monitoring, controlling and logging the state of the processes running in the pipeline.

<!-- ![Grasping R1](images/grasping_r1.png) -->
<p align="center">
    <img src="images/grasping_r1.png" alt="Alt Text" style="width:25%; height:auto;">
</p>

- The **base**: this device is connected to the motors. The base device is supposed to run the `yarp server` entity, a yarp process responsible to provide networking and message management among the base, the torso and the face. In addition to the `yarp server`, another yarp process representing the `base server` is supposed to run inside the base. The `base server` serves as a client process that can communicate with face and torso devices through the `yarp server` entity.
- The **torso**: The device placed in the torso is attached to a router and to a RGBD camera. Analogously to the base device, a `torso server` yarp process is supposed to run inside the device placed in the torso. The key difference at this point is that we don't need to start another `yarp server` entity here. Inside all the devices there's a configuration settled to make them looking for the yarp server in the base device. Therefore the torso device knows that a `yarp server` already running in the base is supposed to be present in order to make it able to communicate with the base and the face.
- The **face**: The device placed in the face is attached to a second RGBD camera. This device follows the same rules of the torso. A `face server` yarp process is supposed to run inside this device, without the need to run another `yarp server` process, since it is supposed to be already running in the base for communication with base and torso.

## 2. How to start up the robot
This section outlines the steps to set up the robot so it’s ready to run your applications.
### Check the robot
- Attach the robot to the battery: if you don't need the robot to move, it's always a good practice connecting it to the power supply, so that it's charged when you need to operate with it. Since this is not going to be a short procedure, you should keep the robot connected to the power supply in order to have the robot's battery as charged as possible. (`TODO: add information on how to correctly attach R1 to the battery`).
- Switch on the CPU and the motors of the robot. For this specific task both the `PC's` and the `motors` of the robot have to be on. Check the little display con R1 base and look for two small rectangular bars near the labels `CPU` and `Motors`. They have to be green (if red, press the button correspondent to the red bar, `PC` for `CPU` and `Motors` for the other one). When swtiching on the CPU button, the 3 devices boot and the router connected to the torso provides a wireless network with 2.4Ghz and 5GHz bands, respectively named `r1003-wifi2.4` and `r1003-wifi`.
- Make sure that the laptop you want R1 to interact with is connected to the robot's router wifi network `r1003-wifi`.

### Convenient Linux terminals setup
On your setup laptop, open 3 terminals. The first one will be for the robot base. The second one will be for the torso's board and the third one for the docker container that will have to run on the laptop

### Set up YARP server and clients for communication
- On the terminal dedicated to the base with `-X` to enable the graphical interface:
    - ssh into the base
        ```bash
        ssh -X /r1-base
        ```
        here, instead of `/r1-base` placeholder, you can use the static IP address related to it, which is supposed to be `192.168.100.10`
    - **[OPTIONAL]** For convenience, execute terminator and divide this newly opened terminal in three (either right click inside the terminator and select "Split vertically/horizontally" or press `Ctrl+Shift+E` or `Ctrl+Shift+O` for splitting vertically or horizontally).
    - In the first "sub-terminal", start a tmux session to run the `yarp server` process (the tmux session is supposed to be used for safety purposes. In this way, if the ssh connection breaks for some reason, the processes inside the session will keep going without affecting the state of the system)
        ```bash
        tmux new -s yarpserver
        ```
    - inside the tmux session, start the yarpserver
        ```bash
        yarpserver
        ```
    - exit the first tmux session with the keyboard shortcut `CTRL + b` followed by `d`
    - On the second "sub-terminal", start another tmux session dedicated for the `base server` yarp process
        ```bash
        tmux new -s yarprun
        ```
    - run a `base server` yarp process
        ```bash
        yarp run --server /r1-base --log
        ```
        here, be careful not to mispell the `/r1-base` identifier, since the configuration assumes to look for it
    - exit the second tmux session with the keyboard shortcut `CTRL + b` followed by `d`
- On the terminal dedicated to the torso:
    - ssh into the torso with `-X` to enable the graphical interface:
        ```bash
        ssh -X /r1-torso
        ```
        here, instead of `/r1-torso` placeholder, you can use the static IP address related to it, which is supposed to be `192.168.100.20` 
    - Start a tmux session dedicated for the `torso server` yarp process
        ```bash
        tmux new -s yarprun
        ```
    - run a `torso server` yarp process
        ```bash
        yarp run --server /r1-torso --log
        ```
        here, be careful not to mispell the `/r1-torso` identifier, since the configuration assumes to look for it
    - exit the tmux session with the keyboard shortcut `CTRL + b` followed by `d`
- On the terminal dedicated to the face:
    - ssh into the face with `-X` to enable the graphical interface:
        ```bash
        ssh -X /r1-face
        ```
        here, instead of `/r1-face` placeholder, you can use the static IP address related to it, which is supposed to be `192.168.100.30` 
    - Start a tmux session dedicated for the `face server` yarp process
        ```bash
        tmux new -s yarprun
        ```
    - run a `face server` yarp process
        ```bash
        yarp run --server /r1-face --log
        ```
        here, be careful not to mispell the `/r1-face` identifier, since the configuration assumes to look for it
    - exit the tmux session with the keyboard shortcut `CTRL + b` followed by `d`
- on the terminal dedicated to the laptop you're working with:
    - Here you just need to run a `console server` yarp process. Note that YARP is not installed on the main R1 laptops. Since laptops are used by many team members, docker containers with YARP installed are typically used in order to keep the laptop clean from arbitrary installations. For this reason, this repo provides some Dockerfiles to build your docker image with all the YARP utilities already installed, in addition to other useful software. After building and starting your docker container, start the `console server` in it:
        ```bash
        yarp run --server /console --log
        ```
        here, be careful not to mispell the `/console` identifier, since the configuration assumes to look for it

If you reached this point without any trouble, the communication among the devices is settled up and you are good to go with the use of the robot.

## 3. Turning on all the needed yarp modules
This section describes the main YARP utilities to run you software applications on the robot, and the main info on how to use them
### YARP utilities
In addition to a communication layer among the devices, YARP provides GUI utilities to control and monitor the robot processes in a flexible way. The main utilities are:
- yarpmanager: the yarp manager provides a GUI for executing modules with ease. You can start the yarp manager by executing the following command:
    ```bash
    yarpmanager
    ```
- yarplogger: the yarp logger provides a GUI to monitor the state of the processes and reports logs for debugging purposes. You can start the yarp logger by executing the following command:
    ```bash
    yarp logger --start
    ```
    executes and starts the yarp logger
- yarp motor gui: provides a GUI for monitoring the state of the motors, or for tuning them to make some part of the robot move with direct kinematics. You can start the yarp motor GUI by executing the following command:
    ```bash
    yarpmotorgui [--robot <robot-name>]
    ```
    where the robot name is an optional parameter indicating the yarp name of the robot you're working with.

### Starting software applications with yarpmanager

`yarpmanager` provides a GUI to collect software applications. The applications are a list of software modules. Each software module is supposed to provide a specifig functionality for the robot.

![YARP Manager GUI](images/yarpmanagergui.png)

Execute `yarp manager`, select the application `Applications>Navigation_ROS2_R1SN003`. A table containing a list of modules will be presented on the screen. We are going to run all the contained modules.

Inside the list, a module may be dependent from the correct execution of the previous ones. For this reason, always remember to launch one module at a time and wait for the red icon shown for every module to become green beforse starting the other applications. Given that, read the following lines before starting any module if you are following this tutorial for the first time.

### Tips for starting the yarprobotinterface
Since the robot is going to do a series of movements in order to calibrate itself, before launching the `yarprobotinterface` module on `yarpmanager`, move the robot away from obstacles in order to avoid collisions.

Once you hit `run` for the `yarprobot interface` on `yarpmanager` wait for the robot to complete its calibration before proceeding with the rest of the modules.

Sometimes, some motors may not start as expected. To check the status of all the motors you can use the `yarpmotorgui`. In the following collapsed section you will find a set of simple instructions to check the system with this tool.

---

**Beware:** this tool gives you the ability to control each joint of the robot independently. If not used with care can potentially damage the robot. Use it only to check the status of all the robot joints unless you know what you are doing

---

<details><summary>Open me</summary>

<p>
For convenience open a new tab in the <code>console</code> terminator terminal (either click with the mouse right button on the terminal and select "Open tab" or, with the terminal on focus, press <code>Ctrl+Shift+t</code>), go to the robot configuration folder

```bash
cd /home/user1/robotology/robots-configuration/R1SN003
```
From here run the following command

```bash
yarpmotorgui
```

On the dialog that will appear after launching the command, un-check the `/cer/all_joints` option and click ok.

<p align="center">
    <img src="images/yarpmotorgui.png" alt="Alt Text" style="width:100%; height:auto;">
</p>

Once the dialog is opened check all the tab for grey, yellow or red colored joints.
- Green means that the joint is enabled and it's fine.
- Grey means that the joint is disabled. Usually it is presented like that because the joint initialization procedure went wrong and the `yarprobotinterface` disabled it for safety. To make it work again you have to stop `yarprobotinterface` and run it again.
- Yellow means that the joint is in an idle state. Always minding that if you don't know the system well you should not take any action unless you are supported by someone with more experience, you can hit the "Run" button to see if the joint area turns green. If it doesn't, you can either close the `yarprobotinterface` and try and run it again or, if you do not need the joint for your test, you can leave it in the idle state.
- Red means that the joint is in a faulty state. If you know the robot and understand what it means, you can try and press the "Idle", wait for the joint area to turn yellow and then press "Run". If it turns green, the joint should be fine. If it doesn't, you can either close the `yarprobotinterface` and try and run it again or, if you do not need the joint for your test, you can leave it in the idle state.

</p>
</details>

### Tips for launching pointCloudCreator
The third module in the yarpmanager app is the `pointCloudCreator`. This module can take some time before being ready to run, so if at a first click on the run button on yarpmanager the module does not start, just wait a little bit.

Once you have followed the tips shown in the lines above, you can proceed with the other applications and then connect all and you should be able to control the robot via the joystick.

Once `rviz2` is opened, verify that you can see the map, the tf tree of the robot, the laser (a set of red dots around the robot) and the local costmap (a square area centered around the robot that shows with a color gradient the actual planning cost for the robots surroundings). If not, probably something went wrong and you need to stop and restart the last 5 modules in the yarpmanager application.

If this doesn't solve the issue, try and stop again the aforementioned modules, got to the `r1-base` terminator, connect to the running docker container and check for `amcl` related processes using `ps aux`. If you find any, just kill them and then try again to run the last five modules of the yarpmanager application.

The last resort, if this last solution doesn't work is to stop every module in the yarpmanager application, close all the things you opened in this tutorial, shutdown the robot and restart the tutorial from the beginning.

### Tips for localizing on rviz2
If do not encounter any issue (or you are able to overcome them) you can now try and localize the robot using the `rviz` `2D Pose estimate` function.

On the top tool bar of `rviz2` click on `2D Pose Estimate`, then press down the left mouse button on the point on the map where robot really is (you don't have to be 100% precise, is just to initialize the localization) and drag in the direction the robot is facing (again, the precision doesn't need to be absolute).

Once the robot is localized, you can unplug it from the power supply and then you are ready to navigate

### Tips for navigating with rviz2

On the top tool bar of `rviz2` click on `2D Goal Pose`. Then press down the left mouse button on a point in the map you want the robot to go and drag in the direction you want the robot to face at the end of the movement.
For starters, select a point not to far from the current robot position and be ready to block the robot with the joystick if something goes wrong (Follow the tips in the next paragraph for using the joystick)

## 4. Move the robot with the joystick

There are 2 joysticks to control the robot navigation:
- the xbox 360 pad: turn on the joystick (by long pressing the `XBox` button) and, once the green light on the pad is steadily on, go to the previously opened tmux session and type
- The stratus steelseries: move the switch on the backside of the controller on ON and check whether or not the for LEDs on the front are blinking or not and then go to the previously opened tmux session and type

### SteelSeries Stratus navigation

The SteelSeries Stratus joystick is the one used as default inside the `Navigation_ROS2_R1SN003` application.

Once you connected the joystick port to `baseControl2` you will be able to use the joystick to move the robot around.
By pressing down the RT button (right trigger) button you gain control of the robot base. By moving the left stick down or up the robot will either move back or forward and by moving the right stick left or right the robot will rotate either counterclockwise or clockwise.

By pressing the button `B` you will disable the wheels motors and by pressing the `A` one you will reenable them. These two buttons are particularly useful to stop the robot to avoid unwanted movements and to be able to move the robot by pushing it around.

By pressing `X` or `Y` you will change the robot speed. `X` for the lower speed and `Y` the higher one. If you want to be conservative, you should always use the lower one.

