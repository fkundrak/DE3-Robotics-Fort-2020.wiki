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