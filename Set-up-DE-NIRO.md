Connect DE NIRO to your laptop using the ethernet cable. \
Establish the connection between DE NIRO and the computer:
```
$ cd ~/catkin_ws
$ ./baxter.sh
```
Enable DE NIRO:
```
$ rosrun baxter_tools enable_robot.py -e
```
_Note: as the arms are untucked from within the code, it is not necessary to do this from the terminal._

Calibrate the grippers (type c and C to calibrate the left and right gripper respectively, pressing Ctrl-C when finished):
```
$ rosrun baxter_examples gripper_keyboard.py
```