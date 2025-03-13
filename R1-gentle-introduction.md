# A gentle introduction to R1
This repo is supposed to contain information on the robot R1 and how to get started with it in a hopefully straightforward way.

## Architecture of the robot
Let's start by describing the architecture that builds up the robot, which is composed by 3 main computational units, respectively placed in the base, in the torso and in the face of R1. In order to make the whole robot work, we need these 3 devices communicate with each other reliably. For this purpose, the YARP software platform is already installed in all the devices. YARP provides utilities to make the devices exchange information, in addition to modules for monitoring, controlling and logging the state of the processes running in the pipeline.

<!-- ![Grasping R1](images/grasping_r1.png) -->
<p align="center">
    <img src="images/grasping_r1.png" alt="Alt Text" style="width:25%; height:auto;">
</p>

- The **base**: this device is connected to the motors. The base device is supposed to run the ```yarp server``` entity, a yarp process responsible to provide networking and message management among the base, the torso and the face. In addition to the ```yarp server```, another yarp process representing the ```base server``` is supposed to run inside the base. The ```base server``` serves as a client process that can communicate with face and torso devices through the ```yarp server``` entity.
- The **torso**: The device placed in the torso is attached to a router. Analogously to the base device, a ```torso server``` yarp process is supposed to run inside the device placed in the torso. The key difference at this point is that we don't need to start another ```yarp server``` entity here. Inside all the devices there's a configuration settled to make them looking for the yarp server in the base device. Therefore the torso device knows that a ```yarp server``` already running in the base is supposed to be present in order to make it able to communicate with the base and the face.
- The **face**: The device placed in the face is attached to 2 RGBD cameras. This device follows the same rules of the torso. A ```face server``` yarp process is supposed to run inside this device, without the need to run another ```yarp server``` process, since it is supposed to be already running in the base for communication with base and torso.

## How to start up the robot

- Attach the robot to the battery: if you don't need the robot to move, it's always a good practice connecting it to the power supply, so that it's charged when you need to operate with it. (```TODO: add information on how to correctly attach R1 to the battery```).
- Switch on the CPU and the motors of the robot. When swtiching on the CPU button, the 3 devices boot and the router connected to the torso provides a wireless network with 2.4Ghz and 5GHz bands, respectively named ```r1003-wifi2.4``` and ```r1003-wifi```.
- Make sure that the laptop you want R1 to interact with is connected to the robot's router wifi network.
- Open a terminal dedicated to the base:
    - ssh into the base
        ```bash
        ssh /r1-base
        ```
        here, instead of ```/r1-base``` placeholder, you can use the static IP address related to it, which is supposed to be ```192.168.100.10```
    - start a tmux session to run the ```yarp server``` process (the tmux session is supposed to be used for safety purposes. In this way, if the ssh connection breaks for some reason, the processes inside the session will keep going without affecting the state of the system)
        ```bash
        tmux new -s yarpserver
        ```
    - inside the tmux session, start the yarpserver
        ```bash
        yarpserver
        ```
    - exit the first tmux session with the keyboard shortcut ```CTRL + b``` followed by ```d``` 
    - Start another tmux session dedicated for the ```base server``` yarp process
        ```bash
        tmux new -s yarprun
        ```
    - run a ```base server``` yarp process
        ```bash
        yarp run --server /r1-base --log
        ```
        here, be careful not to mispell the ```/r1-base``` identifier, since the configuration assumes to look for it
    - exit the second tmux session with the keyboard shortcut ```CTRL + b``` followed by ```d```
- Open a terminal dedicated to the torso:
    - ssh into the torso
        ```bash
        ssh /r1-torso
        ```
        here, instead of ```/r1-torso``` placeholder, you can use the static IP address related to it, which is supposed to be ```192.168.100.20``` 
    - Start a tmux session dedicated for the ```torso server``` yarp process
        ```bash
        tmux new -s yarprun
        ```
    - run a ```torso server``` yarp process
        ```bash
        yarp run --server /r1-torso --log
        ```
        here, be careful not to mispell the ```/r1-torso``` identifier, since the configuration assumes to look for it
    - exit the tmux session with the keyboard shortcut ```CTRL + b``` followed by ```d```
- Open a terminal dedicated to the face:
    - ssh into the face
        ```bash
        ssh /r1-face
        ```
        here, instead of ```/r1-face``` placeholder, you can use the static IP address related to it, which is supposed to be ```192.168.100.30``` 
    - Start a tmux session dedicated for the ```face server``` yarp process
        ```bash
        tmux new -s yarprun
        ```
    - run a ```face server``` yarp process
        ```bash
        yarp run --server /r1-face --log
        ```
        here, be careful not to mispell the ```/r1-face``` identifier, since the configuration assumes to look for it
    - exit the tmux session with the keyboard shortcut ```CTRL + b``` followed by ```d```
- Open a terminal dedicated to the laptop you're working with:
    - Here you just need to run a ```console server``` yarp process. Note that YARP is not installed on the main R1 laptops. Since laptops are used by many team members, docker containers with YARP installed are typically used in order to keep the laptop clean from arbitrary installations. For this reason, this repo provides some Dockerfiles to build your docker image with all the YARP utilities already installed, in addition to other useful software. After building and starting your docker container, start the ```console server``` in it:
        ```bash
        yarp run --server /console --log
        ```
        here, be careful not to mispell the ```/console``` identifier, since the configuration assumes to look for it

If you reached this point without any trouble, the communication among the devices is settled up and you are good to go with the use of the robot.

## YARP utilities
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