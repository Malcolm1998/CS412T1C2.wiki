# 1. Purpose
***
Line Follow Bot is a node where a turtlebot follows a white line that is in front of it.  If there is no white line in front of it, the robot will not move forward.  Line Follow Bot stops at reds lines that cross over the white line, and sometimes performs one of three special events at these lines.  The three special events will be described later.

# 2. Pre-requisites
***
Required: Kobuki Turtlebot, and a RGB-D sensor

First, make sure you have ROS kinetic installed on your machine, follow the [tutorial](http://wiki.ros.org/kinetic/Installation/Ubuntu) on ROS wiki.

After ROS is installed clone the GitHub repository onto the root of your computer, run the following command line commands:

`cd ~`

`git clone https://github.com/Malcolm1998/CS412T1C2.git`

Once you have downloaded the repo, you will have everything you need to run the program.  The repo also has all the source code for the node.  You do not need to move the folder anywhere special as there is no launch file.

# 3. Execution
***
You will need at least three terminals to run the program.  There are three more optional programs you can run.  Here are the three launch files you definitely need.  

`roslaunch turtlebot_bringup minimal.launch`

`roslaunch turtlebot_bringup 3dsensor.launch`

`./line_follower.py`

In order to run the command `./line_follower.py`, you may need to change the file to be an executable.  If you receive an error running that command, run the follow command.  The below command changes the file to now be executable.

`chmod +x line_follower.py`


There are three optional files.  First is roscore, which is the core service of ros.  The second is rviz.  Rviz allows you to see what the robot is seeing.  The last is smach_viewer, which allows you to see the state of the state machine.

`roscore`

`roslaunch turtlebot_rviz_launchers view_robot.launch`

`rosrun smach_viewer smach_viewer.py`

Assuming everything is running, you are now good to go!  Make sure you execute `./line_follower.py` last, otherwise your turtlebot will take off on you before you're ready!  Make sure to have a seatbelt nearby if your laptop is seated on top of the robot.

# 4. Concepts and Code
***
## 4.1 State Machines

There are two states in the state machine.  The forward state, and the wait state.  The two states transition between each other by using the Logitech controller.  Simply press the green 'A' button.  The forward state is initialized with a maximum following distance of 3.

>         smach.StateMachine.add('WAIT', Wait(),
>                                transitions={'start': 'FORWARD', 'done': 'DONE'})
>         smach.StateMachine.add('FORWARD', Forward(follow_distance=3),
>                                transitions={'wait': 'WAIT', 'done': 'DONE'})

## 4.2 The Special Events: Event One

The first special event that follow_line_bot performs is...

>    this is example code 
>         line two 
>         line three

## 4.3 The Special Events: Event Two

The first special event that follow_line_bot performs is...

>    this is example code 
>         line two 
>         line three

## 4.4 The Special Events: Event Three

The first special event that follow_line_bot performs is...

>    this is example code 
>         line two 
>         line three

## 4.5 Other stuff we want to touch on...

Standard introduction for stuff...

>    this is example code 
>         line two 
>         line three