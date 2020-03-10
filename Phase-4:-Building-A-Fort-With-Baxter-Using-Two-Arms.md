### Summary

The third milestone consisted in building the fort using the actual robot Baxter, by using both arms simultaneously. The goal was to place two bricks at the same time to reduce the time taken by the robot to build the fort.

### Video

[![Click to watch](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/thumb_BDual.png)](https://www.youtube.com/watch?v=r0E3hVLgsXE)

### Pseudo code

![Flowchart detailing the pseudo code](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/2arm_flowchart.PNG)

### Executing the code
Connect DE NIRO to your laptop using the ethernet cable. \
Establish the connection between DE NIRO and the computer:
```
$ cd ~/catkin_ws
$ ./baxter.sh
```
Enable DE NIRO and untuck the arms:
```
$ rosrun baxter_tools enable_robot.py -e
$ rosrun baxter_tools tuck_arms.py -u
```
Calibrate the grippers (type c and C to calibrate the left and right gripper respectively, pressing Ctrl-C when finished):
```
$ rosrun baxter_examples gripper_keyboard.py
```
In a new terminal, run the script (replacing 'phase_4 directory' with the folder containing the file):
```
$ cd ~/phase_4 directory
$ python FortGroup3.py
```