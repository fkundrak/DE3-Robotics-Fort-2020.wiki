### Summary

The second milestone consisted of building the fort using the actual Baxter robot. For this phase, the fort was built by placing each brick in series, rather than using both arms to place two bricks at the same time.

### Video

[![Click to watch](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/thumb_BSingle.png)](https://www.youtube.com/watch?v=XkMflY2CXkc)

### Pseudo code

![Flowchart detailing the pseudo code](https://github.com/fkundrak/DE3-Robotics-Fort-2020/blob/master/img/1arm_flowchart.PNG)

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
In a new terminal, run the script (replacing 'phase_3 directory' with the folder containing the file):
```
$ cd ~/phase_3 directory
$ python phase_3.py
```